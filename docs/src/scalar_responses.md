# Scalar responses

A forward model step running in ERT can post named scalar values, such as a
misfit score or a key performance indicator, to the running ERT server. These
values are stored per ensemble and realization and are available for the rest of
the run. fmu-dataio provides two thin helpers around this, plus an ERT workflow
job that uploads the collected values as a table to Sumo once all simulations
have finished.

- {py:func}`fmu.dataio.add_scalar` — post a value from a forward model step
- {py:func}`fmu.dataio.get_scalars` — retrieve all values posted for an ensemble
- `WF_UPLOAD_SCALAR_RESPONSES` — hooked `POST_SIMULATION` workflow job that
  uploads the values to Sumo

```{note}
Scalar responses are **not** registered as configured ERT responses. They do not
appear in the normal response API or plots and cannot be used for observations or
data assimilation. They are intended for lightweight reporting and for making
per-realization summary numbers available in Sumo.
```

## 1. Post a scalar from a forward model step

Inside a forward model step ERT sets the environment variables
`_ERT_ENSEMBLE_ID`, `_ERT_REALIZATION_NUMBER` and `_ERT_SERVER_CONNECTION_FILE`.
`add_scalar` reads these automatically, so all a script needs to do is:

```python
from fmu.dataio import add_scalar

add_scalar("score", 1.5)
add_scalar("oil_in_place_mismatch", 0.021)
```

Rules enforced by ERT:

- `name` must be a nonempty string.
- `value` must be a finite number (no `nan`/`inf`, no booleans).
- Posting the same name again for the same realization replaces the previous value.

A `ValueError` is raised for invalid input and a `RuntimeError` if the script is
not running in ERT (environment variables missing) or the server cannot be reached.

### Register the script as a forward model

Wrap the script in a user-defined forward model so that ERT runs it for every
realization. For example, with a script `compute_score.py` that ends with the
`add_scalar` calls above, create a forward model configuration file
`COMPUTE_SCORE`:

```text
EXECUTABLE compute_score.py
```

and reference it in the ERT config after the jobs that produce the data the
script depends on:

```sql
INSTALL_JOB  COMPUTE_SCORE  <CONFIG_PATH>/../bin/jobs/COMPUTE_SCORE
-- [...] simulator and other forward models
FORWARD_MODEL COMPUTE_SCORE
```

Any existing forward model written in Python can post scalars the same way; the
only requirement is that fmu-dataio is importable in the environment the step
runs in (it is in Komodo).

```{warning}
The file pointed to by `_ERT_SERVER_CONNECTION_FILE` contains a secret
authentication token. Do not print it, copy it into run paths or share it with
untrusted users.
```

## 2. Upload the scalar responses to Sumo

fmu-dataio ships the workflow job `WF_UPLOAD_SCALAR_RESPONSES`. When run after
the simulations it fetches all scalar responses for the current ensemble from the
ERT server, pivots them into one table with a `REAL` column and one column per
scalar name, and uploads that table to Sumo with `content: parameters` and the
name `scalar_responses`. The table has the same shape as the parameters table
uploaded by `WF_CREATE_CASE_METADATA` at the start of the run.

### Prerequisites

- `WF_CREATE_CASE_METADATA` must run with `--sumo` as a `PRE_SIMULATION` hook so
  that the case exists on Sumo (see [Getting started](getting_started.md)).
- `<SUMO_CASEPATH>` must be defined in the ERT config.
- The `SUMO_ENV` environment variable selects the Sumo environment
  (defaults to `prod`).

### ERT configuration

Add the job as a
[`HOOK_WORKFLOW_JOB`](https://fmu-docs.equinor.com/docs/ert/reference/configuration/keywords.html#hook-workflow-job)
running `POST_SIMULATION`:

```sql
DEFINE <SUMO_CASEPATH> <SCRATCH>/<USER>/<CASE_DIR>

-- Register the case on Sumo before the simulations start
HOOK_WORKFLOW_JOB  xhook_create_case_metadata     WF_CREATE_CASE_METADATA     "--sumo"  PRE_SIMULATION

-- Upload the scalar responses once all realizations have finished
HOOK_WORKFLOW_JOB  xhook_upload_scalar_responses  WF_UPLOAD_SCALAR_RESPONSES            POST_SIMULATION
```

No further arguments are needed. The job will log a warning and exit without
uploading if no scalar responses have been posted for the ensemble.

Once uploaded, the table can be found in Sumo under the ensemble with
`data.name: scalar_responses` and `data.content: parameters`, and queried with
the same tooling used for the parameters table.

## 3. Reading scalar responses yourself

`get_scalars` can be used from any ERT workflow or script that has access to the
server connection file, for example when writing a custom workflow job:

```python
from fmu.dataio import get_scalars

for item in get_scalars():
    print(item["realization"], item["name"], item["value"])
```

Each entry is a dictionary with the keys `realization`, `name` and `value`. When
not running inside a forward model step the ensemble id and connection can be
given explicitly:

```python
from fmu.dataio.scalar_responses import ErtServerConnection, get_scalars

connection = ErtServerConnection.from_file("/path/to/ert_server_connection.json")
scalars = get_scalars("<ensemble-uuid>", connection=connection)
```

To access the values after a CLI run has finished, start a server for the same
configuration with `ert api config.ert` and point `ErtServerConnection.from_file`
at the connection file it writes.
