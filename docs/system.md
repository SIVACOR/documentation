---
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# System Description

```{code-cell} python
:tags: ["remove-input", "remove-output"]

import csv
from pathlib import Path

from IPython.display import HTML

nodes = list(csv.DictReader(Path("_data/jetstream2-nodes.csv").open()))
node = next(n for n in nodes if n["default"] == "true")
disk_gb = node["disk_gb"]
memory_reserve_gib = str(int(node["memory_gib"]) - int(node["memory_available_gib"]))
upload_max_gb = node["upload_max_gb"]
user_quota_gb = node["user_quota_gb"]

L, R = 'style="text-align:left"', 'style="text-align:right"'
table = (
    "<table>\n<thead><tr>"
    f"<th {L}>Size</th><th {L}>Processor</th><th {R}>Available to your analysis</th>"
    f"<th {L}>Disk</th></tr></thead>\n<tbody>\n"
)
for n in nodes:
    disk = f"{n['disk_gb']} GB" + (" (by request)" if n["by_request"] == "true" else "")
    table += (
        f"<tr><td {L}>{n['memory_gib']} GiB</td><td {L}>{n['cores']} cores ({n['processor']})</td>"
        f"<td {R}>≈{n['memory_available_gib']} GiB</td><td {L}>{disk}</td></tr>\n"
    )
table += "</tbody>\n</table>"
size_table = HTML(table)
```

SIVACOR operates through a series of Trusted Research Performances (TRPs) that ensure computational reproducibility. TRPs are standardized, verifiable processes that form the foundation of transparent computational research. For more information about TRPs, see the [TRACE Specification](https://transparency-certified.github.io/trace-specification/docs/trov-vocabulary/).

(hardware-capabilities)=
## Hardware capabilities

Every submission runs on its own virtual machine, created when your job starts and
destroyed when it finishes. Your code is the only thing running on it, and nothing is
carried over from one submission to the next.

**You choose the size** when you submit — see [choosing the machine
size](step2-choosing-image.md#worker-size). New submissions default to the smallest.

```{code-cell} python
:tags: ["remove-input"]

size_table
```

Your analysis gets all of the cores, and all of the memory except a small reserve —
about {eval}`memory_reserve_gib` GiB is held back so that the machine itself, and the agent supervising your
run, cannot be starved by the analysis. That reserve is why each "available" figure is
lower than the size's name, and it is an approximation: the exact limit is reported in
your run's performance data.

An analysis that tries to exceed the limit is stopped, and the job log says so and names
the figure. It is not silently slowed down or swapped to disk.

**Disk is the same at every size.** A larger machine buys memory and cores, never space.

The {eval}`disk_gb` GB of disk is shared between your replication package and the software image it runs
in — see [Package must be able to run on the SIVACOR workers](step0-prepare.md#size-considerations) when preparing your
package.

A submission may additionally be given a **temporary scratch disk**, of a size it asks for, on top of
the machine's own {eval}`disk_gb` GB. It is granted per account on request, created for the one submission and
destroyed with the machine — see [extra scratch disk](step2-choosing-image.md#scratch-disk). Nothing
about the record of your run changes: the files are in the usual working directory and are hashed
into the TRO like any other.

### Limits

- **Run time.** A run is stopped after **7 days**.
- **Sign of life.** A run that reports no activity for **30 minutes** is marked as failed,
  on the assumption that the machine running it has been lost.
- **Retention.** Submissions are deleted **14 days** after they are submitted.
- **Uploads.** A single archive may be at most {eval}`upload_max_gb` GB, and each user may store up to {eval}`user_quota_gb` GB.
- **One at a time.** You can have only one submission in progress at a time.

At busy times, your submission may have to wait for a machine to become available before it
starts. See [Monitoring Jobs](step3-monitoring.md).

(tro)=
## TRO: Trusted Research Object

TRACE Systems produce Transparency-Certified Research Objects (TROs) which can be used for dissemination and review.

A TRO is an aggregation of computational research artifacts, records of their execution within a particular system, technical metadata about their contents, digitally signed by the system within which they are executed. [more](https://transparency-certified.github.io/trace-specification/docs/elements/#element-tro).

## TRS: Trusted Research System

A TRO says what SIVACOR guaranteed about each step of a run. Each of those claims is backed by a
**capability** SIVACOR declares — something the system itself enforces, whatever the replication
package does — and the TRO names the capability that backs each claim. SIVACOR declares the four
[capabilities](https://transparency-certified.github.io/trace-specification/docs/trov-vocabulary/#predefined-values-trs-capability-types)
below.

Each has a permanent identifier under `https://sivacor.org/trs/`, which leads to its section on
this page.

% The labels below are the targets of the permanent identifiers
% https://sivacor.org/trs/<kind>/<slug>, which redirect to #trs-<kind>-<slug> on this page.
% Never rename or remove one, whatever happens to the headings.

(trs-capability-environment-isolation)=
### Environment isolation

|                |                                                                 |
|----------------|-----------------------------------------------------------------|
| Identifier     | `https://sivacor.org/trs/capability/environment-isolation`      |
| Capability     | `trov:CanIsolateEnvironment`                                    |
| Backs the claim | `trov:EnvironmentIsolation`, made for every step of every run  |

Your code cannot reach anything on the machine outside the container it runs in. Each step runs in
a container that sees only:

- your project, at `/workspace`;
- a temporary directory, `/tmp`, belonging to this submission alone;
- for Stata images, the Stata license file, read-only.

It runs as an unprivileged user and cannot control the container engine. Except in MATLAB/Dynare
images, whose software has to write to its own home directory, the container's own filesystem is
read-only, so only `/workspace` and `/tmp` can be written to. Each submission also has a [virtual
machine of its own](#hardware-capabilities), created for it and destroyed afterwards, so nothing
from another researcher's run is present.

(trs-capability-internet-isolation)=
### Internet isolation

|                |                                                                         |
|----------------|-------------------------------------------------------------------------|
| Identifier     | `https://sivacor.org/trs/capability/internet-isolation`                 |
| Capability     | `trov:CanProvideInternetIsolation`                                      |
| Backs the claim | `trov:InternetIsolation`, made only for steps run with **Net Isolation** on |

A step run with [network isolation](step2-choosing-image.md#network-isolation) has no network at
all: its container is created with networking disabled, so it has no network interface other than
loopback, and nothing outside it can be reached. A step run with isolation off makes no claim about
the network, and the TRO says nothing about it for that step.

MATLAB/Dynare images check out their license from a license server over the network, so steps using
them have to run with isolation off, and their TROs make no Internet isolation claim for those steps
— see [MATLAB environments](images.md).

(trs-capability-non-interactive-execution)=
### Non-interactive execution

|                |                                                                     |
|----------------|---------------------------------------------------------------------|
| Identifier     | `https://sivacor.org/trs/capability/non-interactive-execution`      |
| Capability     | `trov:CanPreventAuthorIntervention`                                 |
| Backs the claim | `trov:NonInteractiveExecution`, made for every step of every run   |

Once a run starts, nobody can change it. No terminal or input is attached to the container, and
there is no way to log in to the machine or the container running it. The run works on its own copy
of your package, on that machine, so nothing you do on the website reaches it. The one action you
have during a run is to cancel it, which ends the run.

(trs-capability-technical-enforcement)=
### Technical enforcement

|                |                                                                         |
|----------------|-------------------------------------------------------------------------|
| Identifier     | `https://sivacor.org/trs/capability/technical-enforcement`              |
| Capability     | `trov:CanEnforceCapabilitiesTechnically`                                |
| Backs the claim | `trov:CapabilitiesTechnicallyEnforced`, made for every step of every run |

Everything above is enforced by software, not by policy or by trust in the replication package: it
is how SIVACOR configures the container it creates for each step. That configuration is recorded in
each step's performance data in the TRO (`sivacor:DockerRunArgs`, with the values of any secrets
removed), so a reader can see what was enforced for that step.

## TRPs: Trusted Research Performances

Each step of your workflow, and the filtering that follows the last one, is recorded as a **Trusted
Research Performance** (TRP), and every TRP follows one of the two procedures below. Like the capabilities, each procedure has a permanent identifier under
`https://sivacor.org/trs/`, which leads to its section on this page.

(trs-procedure-container-run)=
### Container execution

Runs one step of your workflow: the main file you chose, in the software image you chose.

|                |                                                               |
|----------------|---------------------------------------------------------------|
| Identifier     | `https://sivacor.org/trs/procedure/container-run`             |
| Procedure      | `trov:OperatingProcedure`                                     |
| Purpose        | Execute computational research within a container environment |

**Process**:

- Uses a container image from a pre-specified list as the execution environment
- Provisions an execution environment
- Runs the container, using the user-provided ZIP file and entry point.
- Captures execution logs and outputs
- May be called multiple times in a chained execution, with each run updating the project space.

**Inputs**:

- Container image reference from the pre-specified list
- Execution parameters: network isolation, name of entry point
- Resource allocation: the machine size the submission asked for, and any extra scratch disk it was
  granted — one of each per submission

(trs-procedure-workspace-pruning)=
### Artifact filtering

% Linked from every signed TRO (rdfs:seeAlso on the pruning step,
% girder-sivacor#181): keep this label even if the heading changes. It is on
% the paragraph, not the heading, because two labels on one heading replace
% each other.
(trp-artifact-filtering)=
The last step of every run, which removes the files the published package should not contain.

|                |                                                                                                       |
|----------------|-------------------------------------------------------------------------------------------------------|
| Identifier     | `https://sivacor.org/trs/procedure/workspace-pruning`                                                 |
| Procedure      | `trov:OperatingProcedure`                                                                             |
| Purpose        | Process and filter research artifacts according to `.sivacorignore` specifications before publication |

**Process**:

- This is always the last step, and it is recorded even when no file is removed.
- Its description states how many files were removed, e.g. `SIVACOR Workspace pruning step (0 files removed)`.
- With [Keyed Hashing](#keyed-hashing) on, the arrangement it produces is the only one
  fingerprinted with standard SHA-256 as well as the submission's secret HMAC key, so the published package can be checked by anyone while removed
  files cannot be guessed from their fingerprints (see [About the TRO HMAC key](#tro-hmac-key)).
- Parses the `.sivacorignore` file from the user-provided ZIP file
- Applies pattern matching to identify files and directories to exclude
- Filters the output artifacts based on the ignore rules
- Preserves the directory structure of remaining files

**Inputs**:

- Project space from all previous TRPs
- `.sivacorignore` configuration file

