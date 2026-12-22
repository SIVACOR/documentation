(tutorial-ai-assistant)=
# Tutorial: Running SIVACOR from an AI assistant

You can connect an AI assistant such as Claude to SIVACOR and ask it, in plain language, to run
and follow your submissions: *"Run my upload `replication.zip` with R 4.6, `main.R` as the main
file, and tell me when it finishes."* It talks to SIVACOR through SIVACOR's
[MCP](https://modelcontextprotocol.io) server, at:

```
https://mcp.sivacor.org/mcp
```

The assistant signs in **as you**, after you approve it, so it can do nothing you could not do in
the [web interface](https://submit.sivacor.org) yourself.

## What an assistant can and cannot do

It can:

- list the software environments and versions you can run, and the memory and scratch-disk
  limits of your account;
- list the packages you have uploaded and not yet submitted;
- submit one of them, with the stages you describe;
- follow a submission's progress, read its log and the output your analysis printed, and cancel
  it;
- list your recent submissions, and the files a finished one produced, including the signed TRO.

It **cannot**:

- **upload a package.** Upload it in the web interface first ([Step 1](step1-upload.md)); the
  assistant then finds it.
- **set secrets** (environment variables such as API keys). A workflow that needs them must be
  submitted from the web interface. This is deliberate: anything you give an assistant is seen by
  its provider.
- **delete a submission.** Use the web interface.
- **give you the secret key** of a submission with [Keyed Hashing](#keyed-hashing). Download it
  from the web interface.
- **download files for you.** It tells you what was produced; download it from the web
  interface ([Step 4](step4-download.md)).

## Connecting

Add SIVACOR as a remote MCP server (in some apps a *custom connector*) with the URL above. In
Claude Code, for example:

```
claude mcp add --transport http sivacor https://mcp.sivacor.org/mcp
```

then run `/mcp` and choose to authenticate.

Your browser opens SIVACOR's sign-in. Log in as you do for the web interface, then read the
consent screen and approve. It asks for one permission, *Run SIVACOR submissions*, and lists what
that includes. One line, *Change your data*, can read broadly: the only place you can write to is
your own uploads, and **a submission cannot be deleted** through an assistant at all.

:::{note} Administrator accounts cannot connect an assistant. Use an ordinary account.
:::

## Things to know while it runs

- **Waiting for a machine is normal.** Every submission gets its own worker machine, and starting
  one routinely takes several minutes. The assistant is told this and should keep checking rather
  than cancel; if it suggests cancelling while the submission is *waiting for a worker*, tell it
  to wait.
- **One submission at a time.** As in the web interface, a new submission is refused while
  another of yours is still running.
- **A limited number per hour.** Submissions made through an assistant are limited per hour (10
  by default), so that one stuck in a retry loop cannot use up the shared machines. The refusal
  says when you can try again. The web interface is not limited this way.
- **An uploaded package runs once.** Submitting a package moves it out of your uploads. To run it
  again, upload it again; the assistant will say so if you ask it to resubmit the same file.

## What the assistant's provider sees

Whatever SIVACOR returns to the assistant is sent to the company that runs it, under **their**
privacy policy: the names and sizes of your uploaded files, the titles of your submissions (which
contain your name), progress and error messages, your job logs and the output your analysis
printed, and the TRO, which lists the files in your package. Do not connect an assistant to
SIVACOR for a package whose file names, logs or printed output you may not share with that
provider. See section 5 of the [privacy policy](https://submit.sivacor.org/privacy).

## Disconnecting

Open your account page at [girder.sivacor.org](https://girder.sivacor.org) and use the
**Connected apps** tab. Disconnecting removes the assistant's access at once (a request already in
progress may still finish within a minute). Deleting your SIVACOR account disconnects everything.
