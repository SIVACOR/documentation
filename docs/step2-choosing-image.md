---
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Choosing Software and Running Jobs

```{code-cell} python
:tags: ["remove-input", "remove-output"]

import csv
from pathlib import Path

from IPython.display import HTML

nodes = list(csv.DictReader(Path("_data/jetstream2-nodes.csv").open()))
disk_gb = next(n for n in nodes if n["default"] == "true")["disk_gb"]

L, R = 'style="text-align:left"', 'style="text-align:right"'
table = (
    "<table>\n<thead><tr>"
    f"<th {L}>Size</th><th {R}>Cores</th><th {R}>Available to your analysis</th>"
    f"<th {R}>Disk</th><th {L}>Relative cost</th></tr></thead>\n<tbody>\n"
)
for n in nodes:
    cost = f"{n['relative_cost']}×" + (" — by request" if n["by_request"] == "true" else "")
    table += (
        f"<tr><td {L}>{n['memory_gib']} GiB</td><td {R}>{n['cores']}</td>"
        f"<td {R}>≈{n['memory_available_gib']} GiB</td><td {R}>{n['disk_gb']} GB</td>"
        f"<td {L}>{cost}</td></tr>\n"
    )
table += "</tbody>\n</table>"
size_table = HTML(table)
```

If the upload was successful, scroll down.

![Upload page continued](images/sivacor-image-choice-chained.png)

## Choose software and version

Choose a **Software Environment** from the curated list, which is grouped by software (Stata, R, MATLAB, Julia) — see [Available Software](images.md) for what each one contains. Then choose its **Version**; generally, the latest version should work.

:::{attention} Software missing?

If you need a different software environment, please contact us.

:::

## Identify the main file

Identify the name of the main file. This is the file that will be executed by SIVACOR. 

:::{warning} Use proper case.

Please be sure to use the proper case (`main.do` is not the same as `MAIN.do`). Include the extension (`.R`, `.do`,  `.jl`, `.m`).[^main-file-extension]

:::

The file does not have to sit at the top of your package: SIVACOR searches the whole package for
that name, and runs it from the directory it was found in.

:::{warning} The name must be **unique within the package**
:class: dropdown 

If `main.R` exists in both
`code/` and `code/archive/`, SIVACOR cannot tell which one you meant and the run fails before it
starts, listing every copy it found. Rename or remove the extra copies in the archive you upload.


:::

:::{tip} If your code needs packages...
:class:  dropdown

 If your code needs packages, we suggest adding a setup step as the first part, and using a separate setup script, see [Step 0](#dependencies). Setup scripts typically require the network to be enabled, thus [**network isolation**](#network-isolation) should be disabled *for that step* — and left on for the analysis step that follows.

:::

:::{hint} About alternate extensions
:class: dropdown

Some software have multiple ways they can be invoked. For instance, you might use a RMarkdown file (`.Rmd`) instead of a plain R script (`.R`), or a Jupyter notebook (`.ipynb`) instead of a plain script. SIVACOR executes code using methods defined for each software, **not by extension**: an R environment always runs your main file through R, a Stata environment always through Stata. Naming a `.Rmd` or an `.ipynb` as the main file therefore does not work on its own — you need a **wrapper script**, in the environment's own language, that your main file points to.

To render an RMarkdown document, the main file would be an ordinary `.R` script:

```{code} R
:filename: main.R
# Render RMarkdown
# Assert that rmarkdown is available
if (!requireNamespace("rmarkdown", quietly = TRUE)) {
  stop("rmarkdown package is required but not installed")
}
rmarkdown::render("main.Rmd")
``` 

A Jupyter notebook can be driven the same way, from a script in whichever of the supported languages the notebook's kernel uses.


Note also that many of these "fancier" methods require numerous additional packages just to handle the wrapper. For instance, to render a Jupyter notebook, 31 additional packages must be installed solely to render it. For RMarkdown, 12 additional packages are necessary.

:::

[^main-file-extension]: If you do not see extensions on your laptop, Windows and MacOS turn them off by default. See guidance for [Windows](https://learn.microsoft.com/en-us/answers/questions/4349805/how-can-i-get-the-extension-to-display-along-with), [MacOS](https://support.apple.com/en-ca/guide/mac-help/mchlp2304/mac), or [this one](https://learning.compuscholar.com/course_includes/Showing_File_Extensions.pdf).

(network-isolation)=
## Network isolation

Each step has a **Net Isolation** toggle. It is
**off by default**. The toggle is active for that step only.

When network isolation is turned on, your code has **no network access** for the entire step. No API can be called, and no websites can be accessed. No setup code installing packages can be run. Check the [Software images](images.md) page for notes for each software.

:::{important} Turning on network isolation increases the credibility of your analysis.
:class: dropdown

**Isolation is recorded as part of the [TRO](tro).** A step run with Net Isolation on records an
`InternetIsolation` attribute in the signed TRO declaration — evidence to a future reader that the
result could not have come from anywhere but the materials you uploaded. This is harder to infer in the absence of the system-specific certification of network isolation.

:::


(chained-runs-steps)=
## Optional chained runs (steps)

You can chain multiple runs together, by selecting the `+ ADD STEP` button. Each run starts in a fresh copy of its software environment. Each run inherits the workspace modified by the previous run, so the output of one run will be made available as input to the next run.

![Chaining runs](images/sivacor-image-choice-chained-2.png)

::::{admonition} Advanced configuration of steps
:class: seealso dropdown

If you need to repeatedly run similar jobs on SIVACOR, you can describe the steps in a file
and import it instead of filling in the form. Expand **Optional: Import workflow definition**
at the top of the submission form, then choose or drag in a `YAML` or `JSON` file (any file
name, up to 256 KB). The file is checked before anything is filled in, and you will be told
which step is at fault if something is wrong — for example if a software environment or version is not one of
the [curated ones](images.md).

Importing replaces whatever is currently in the form, so you can always review and adjust
the steps before running.

A [finished run](download-success) provides a working `Workflow definition` to download; this is an easy way to get  valid file after an initial manual configuration.

Expected configuration:

```yaml
stages:
  - image_name: sscng/stata15
    image_tag: "2023-01-27"
    main_file: main_step1.do
    network_isolation: true
  - image_name: rocker/tidyverse
    image_tag: "4.6.1"
    main_file: main_step2.R
    network_isolation: false
env_secrets:
  - key: API_TOKEN
    value: s3cret
```

`image_name`, `image_tag` and `main_file` are required for every step;
`network_isolation`, `env_secrets` and `resources` are optional. A file with no `resources`
block leaves the [machine size](#worker-size) as chosen on the form:

```yaml
resources:
  memory_gb: 60
stages:
  - image_name: rocker/tidyverse
    image_tag: "4.6.1"
    main_file: main.R
```

`memory_gb` must be one of the sizes in the [machine size](#worker-size) table. A file naming a size that is no longer
offered is refused rather than quietly run on a different machine, and the message names the sizes
that are available.

`resources` may also carry `disk_gb`, for [extra scratch disk](#scratch-disk) — but only if your own
account has an allowance for it. A downloaded `Workflow definition` carries the figure the run was
granted, so a file that came from somebody else may ask for more than you can have; the import is
then refused and names your limit. A run that used no extra disk has no `disk_gb` line at all.


::::

:::{tip} If your code requires dependency  installation or data downloads, use split processing.
:class: dropdown

If you [install user-contributed packages or dependencies](step0-prepare.md#dependencies)
 (Stata, R, Julia) or need to download data from internet resources (API), you should split this into its own [step](chained-runs-steps). Install packages and download data in a first
step with isolation **off**, then run the analysis in a second step with isolation **on**.


```yaml
stages:
  - image_name: sscng/stata15
    image_tag: "2023-01-27"
    main_file: step1_setup.do
    network_isolation: false
  - image_name: sscng/stata15
    image_tag: "2023-01-27"
    main_file: step2_analysis.do
    network_isolation: true
```

:::


(advanced-settings)=
## Advanced settings

Several advanced parameters are in a dropdown menu. 

![Advanced panel](images/sivacor-advanced-panel.png)


:::{warning} These are global settings.

Each setting applies to the **whole** submission.

:::

- [**Worker Size**](#worker-size): the type of machine your submission runs on
- [**Extra Scratch Disk**](#scratch-disk): a temporary disk in addition to the machine's own disk space
- [**Environment Secrets**](#environment-secrets): values passed to your code as environment variables. 
- [**Keyed Hashing**](#keyed-hashing): protects the contents of restricted files you remove with
  `.sivacorignore`. Off by default.


::::{note} Additional resource: Increased machine size
:name: worker-size
:class: dropdown

Under **Advanced**, **Worker Size** sets the machine your submission runs on. It applies to the
whole submission: every step runs on the same machine.

```{code-cell} python
:tags: ["remove-input"]

size_table
```

**Submissions default to the smallest size.** Only request more if you know that you need more. The output from a run shows what your last run
actually used, as a share of what it was allowed.

:::{admonition} Where to find run statistics
:class: dropdown hint

A finished run reports its **peak memory** and **peak disk** use on the submission page, beside
the download links, as a share of what the machine allowed. Those two figures are what to size the
*next* run on: a run that peaked at 40 % of a 30 GiB machine has no reason to ask for 60 GiB.

![Run statistics](images/sivacor-completed-run-full-highlight.png)
:::

:::{important} Key points to consider


- **Disk does not grow with machine size.** Every size has the same {eval}`disk_gb` GB primary disk, shared between your package
  and the software environment. If you have run out of *disk*, a bigger machine will not help: ask for
  [extra scratch disk](#scratch-disk) instead. See
  [Step 0](step0-prepare.md#size-considerations).
- **Cores and memory are tied, not chosen separately.** 
- **The usable disk and memory size is always lower than the  name suggests.** A small amount is reserved for the operating system itself. 
- The two **largest sizes are not selectable** by default. They must be requested, see **Requesting additional resources**.
:::
::::

::::{note} Additional resource: Extra scratch disk
:name: scratch-disk
:class: dropdown


**Extra Scratch Disk** asks for a temporary disk *in addition to* the machine's primary {eval}`disk_gb` GB disk. It is enabled only upon request, see **Requesting additional resources**.

Once your account has a scratch disk allowance:

- enter the number of gigabytes you want for **this** submission, up to your allowance. Requests are rounded **up** to the nearest 10 GB;
- **no changes are needed** for your analysis. Your code sees a single filesystem. 
- the requested number is not preserved from one run to the next - it must be re-entered every time you submit a job.

:::{important}

- **This is disk, not memory.** If a run was stopped for using too much *memory*, pick a larger [machine size](#worker-size) instead.
- **Ask for what you need, not the maximum.** The space comes from a shared pool, and is in competition with any other submissions. If you request a large amount, other submissions asking for space may have to
  wait. 


:::
::::


::::{note} Requesting additional resources
:name: request-resources
:class: dropdown


To request additional resources, send an email to [support@sivacor.org](mailto:support@sivacor.org). 

:::{admonition} Information requested
:class:  seealso

SIVACOR uses a limited allocation of compute resources. The largest machine sizes cost the project four and eight times the smallest, and additional volumes are similarly limited. We review requests sent to [support@sivacor.org](mailto:support@sivacor.org). Please  say what you are running and why it needs the additional resources. Once your account is authorized to use the larger machine sizes, they become selectable. If authorized to use additional volumes, the field becomes editable.

:::
::::


:::::{note} Environment variables
:name: environment-secrets
:class: dropdown

You can set environment variables for your job by using the `env_secrets` block in a workflow definition file, or by entering them in the submission form. These variables are available to your code during execution.

![Entering environment variables](images/sivacor-fred-apikey.png)

:::{admonition} Workflow YAML Example
:class:  tip

```yaml
env_secrets:
  - key: API_TOKEN
    value: s3cret
```

:::

:::{danger}

Secrets imported from a file are placed in the form and sent with the submission, but they are never stored in your browser, and they are never included in a downloaded `Workflow definition`. If you share a workflow file that you wrote by hand, remember to remove any `env_secrets` from it first.

:::

:::::

::::{note} Protecting removed data: Keyed Hashing
:name: keyed-hashing
:class: dropdown

The signed record of your run (the TRO) fingerprints every file at every step, including files
that [`.sivacorignore`](step0-prepare.md#excluding-files-from-final-package) later removes from
the published package. By default these are standard SHA-256 fingerprints, which anyone can
compute. For a small or predictable file — a short table of incomes, a list of firm identifiers —
someone could guess its contents, fingerprint the guess, and compare.

**If your package contains restricted data that you remove with `.sivacorignore`, turn on Keyed
Hashing.** SIVACOR then generates a secret key for your submission and fingerprints every file
with it (HMAC-SHA-256), so nobody without the key can test a guess. The published package can
still be checked by anyone: its files also get standard fingerprints, after the removal.

![Keyed Hashing switch](images/sivacor-keyed-hashing.png)

With it on, you receive one more download, the **TRO HMAC key**, which you must keep and must not
publish. See [About the TRO HMAC key](#tro-hmac-key) for what it protects, what it does not, and
who to share it with. If you remove nothing, or only files that could be published anyway, leave
it off: there is then no key to keep.

:::{admonition} Workflow YAML Example
:class:  tip

```yaml
keyed_hashing: true
```

A `Workflow definition` downloaded from a run that used Keyed Hashing includes this line.

:::

::::

## Submitting jobs

Then click on the `Run Replication Workflow` button.

![Submit job](images/sivacor-image-run-chained.png)

:::{hint}
If the button is greyed out, the upload has not finished, or the uploaded file was deleted. The
button says which. See [Step 1](step1-upload.md).
:::



## ℹ️ FAQ

See the [FAQ](faq.md#choosing-software-and-running-jobs).
