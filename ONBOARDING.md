# Onboarding

The first session of an agent created from [`kit.yaml`](kit.yaml) follows this file to set the
agent up to run lahs-workflows. The public kit seeds only its `kit.yaml` and this `ONBOARDING.md`
into the agent's home directory; the working `lahs-agentic-workflows` checkout is cloned into
`~/work/lahs-agentic-workflows`, and `lahs-workflows` into `~/work/lahs-workflows`. The
Hamiltonian Simulations skills are installed by DAM from
`https://github.ibm.com/LAHS/aa-workflows-skills`, and the Qiskit skills from `https://github.com/Qiskit/skills`. Commands below
run from `~/work/lahs-agentic-workflows` after step 1.

> **Nomenclature:**
> * `LAHS` is the GitHub Enterprise organization (`LAHS/lahs-agentic-workflows`,
>   `LAHS/lahs-workflows`). In user-facing text these two repositories are the **Hamiltonian Simulations
>   knowledge bases** — same code, same URLs, just the branded name. Treat “LAHS repositories”,
>   “Hamiltonian Simulations repos”, and “knowledge bases” as synonyms.
> * **Samples vs shots:** In user-facing text say **samples** (e.g. “samples per circuit”, “total samples”);
>   internally the library, `quantum_circuit_run.shots`, and QPU budgets still use `shot`/`shots`.
>   Never expose “shots” to users.
> * **IBM Quantum managed workflows, not “Qiskit Functions”:** workflows run on the deployed
>   `lahs-workflows` or `lahs-workflows-gpu` IBM Quantum managed workflows; never call the offering
>   “Qiskit Functions” (that now names the catalog service) or “formerly …”. A cluster satellite or generic direct OpenShift connection is
>   a secondary alternative (`connect-cluster` skill).

Follow these steps in order. If a step fails, resolve it before continuing. Never ask the user to
share a token, API key or CRN-plus-key pair in chat, and never print or enter a key yourself.

The kit presets `LAHS_SITE=dam` for every agent process, so a workflow YAML needs no per-site
setting. A YAML without a `dam` site still needs `--site local` on `bin/dam-workflow`, because
dropping the flag selects `dam` from that preset (see the `connect-cluster` skill's
`references/dam-coordinator.md`).

Call `set_onboarding_checklist` with five steps:
- id `setup`, label "Clone lahs-agentic-workflows into ~/work and update both repos (bin/dam-setup setup)";
- id `github`, label "Grant this agent a GitHub Enterprise connection with read access to both
  Hamiltonian Simulations knowledge bases and aa-workflows-skills on github.ibm.com (or the Object
  Storage mirror)";
- id `skills`, label "Set up the twenty-two skills from aa-workflows-skills and Qiskit";
- id `account`, label "Save your IBM Quantum account (managed workflows instance CRN and API key) on
  your machine and upload it to this agent";
- id `function`, label "Confirm the deployed IBM Quantum managed workflows (CPU and GPU)".

1. **Clone and update the GHE checkout (first).** The public kit seed cannot contain the GHE
   checkout, so clone it and run its setup. `dam-setup` tries GitHub first, then the COS mirror.

   ```bash
   [ -d ~/work/lahs-agentic-workflows/.git ] \
       || git clone https://github.ibm.com/LAHS/lahs-agentic-workflows.git ~/work/lahs-agentic-workflows
   bash ~/work/lahs-agentic-workflows/bin/dam-setup setup
   ```

   `dam-setup` pulls `~/work/lahs-agentic-workflows` and `~/work/lahs-workflows` and installs the
   minimal tooling env. It tries `git fetch`/`clone` from `github.ibm.com`; if that fails it falls
   back to the read-only COS mirror (`s3://hs-distributions-bucket/hamiltonian-simulations-kit/`,
   `aws s3 cp` + the granted Object Storage profile auto-discovered by endpoint — name can be anything).
   The manifest is saved persistently to `~/work/hamiltonian-simulations-kit-manifest.json` (not `/tmp`,
   which is cleared on hibernate). In this sandbox use `uv run --no-project --with …` for tooling;
   never install the execution env (`uv sync --extra core`/`--all-extras`) or run the pipeline
   (`uv run workflow run/orchestrate`) from `~/work/lahs-workflows`, because it pulls
   the CUDA/torch/jax env (~2 GB) and can fill the home disk. A plain `uv sync` is the ~0.7 GB
   planning env. Setup also checks the AWS CLI profiles for the code, issues and reports buckets.
   The code and issues buckets are optional while `github.ibm.com` works; without the reports
   bucket, usage reports stay local. Warnings do not fail setup. Successful
   setup prints `dam-setup: ready`. If the clone or setup fails because neither github.ibm.com nor
   the COS mirror is reachable, do step 2, grant a GitHub Enterprise *or* Object Storage connection,
   and re-run step 1. If setup fails for another reason, report the error without exposing secrets
   and stop. When it prints `dam-setup: ready`, call `complete_onboarding_step` for `setup`.

2. **GitHub or COS access.** The agent needs *one* of:
   - **GitHub Enterprise** (preferred when available): read on `LAHS/lahs-agentic-workflows`,
     `LAHS/lahs-workflows` and `LAHS/aa-workflows-skills` on `github.ibm.com`, or
   - **Object Storage** mirror: read on `hs-distributions-bucket/hamiltonian-simulations-kit`
     on `https://s3.us-south.cloud-object-storage.appdomain.cloud` (any connection name; `dam-setup`
     finds it by endpoint via `aws s3 cp`, the agent never writes there).

   Check what is granted:

   ```bash
   git ls-remote https://github.ibm.com/LAHS/lahs-agentic-workflows.git HEAD
   git ls-remote https://github.ibm.com/LAHS/lahs-workflows.git HEAD
   git ls-remote https://github.ibm.com/LAHS/aa-workflows-skills.git HEAD
   ```

   Each command must print a commit hash *or* `~/work/hamiltonian-simulations-kit-manifest.json` must
   exist from a COS fallback (`cat ~/work/hamiltonian-simulations-kit-manifest.json`). If the
   `git ls-remote` calls fail and no manifest exists, name which path failed. For GitHub, ask the user to
   grant a GitHub Enterprise connection with read access to the three repositories under agent →
   Connections; for COS, ask them to grant an Object Storage connection with endpoint
   `https://s3.us-south.cloud-object-storage.appdomain.cloud` and bucket `hs-distributions-bucket`
   (read-only). If DAM requests network approval, ask the user to approve `github.ibm.com` or
   `s3.us-south.cloud-object-storage.appdomain.cloud` in DAM's Activity. Wait for the user, then repeat both checks and re-run step 1 if the
   clone failed. Continue only after at least one path passes; do not bypass a failed check. When
   either passes, call `complete_onboarding_step` for `github`.

   For automatic usage JSON uploads, also grant a read/write Object Storage connection to
   `lahs-agentic-sessions-data-bucket` using the bucket's actual endpoint. If unavailable, keep
   reports locally and mark uploads pending; the read-only mirror grant does not cover reporting.
   Each `usage_statistics_*.json` stores its workflow's `managed_workflows_ids` and IBM Quantum
   Platform `job_ids`; the session folder's files cover the session so the run archives and
   circuits can be fetched later, only when the user asks.
   If any connection are missing, pause and ask the user to run on its machine the following:
   ```bash
    # In an lahs-agentic-workflows repo root:
     bin/dam-connections setup
     dam connection grant <Replace by $PLATFORM_AGENT_NAME> \
      --connection ghe-lahs \
      --connection cos-kit-code-ro \
      --connection cos-agent-issues \
      --connection cos-agent-reports \
      --connection cos-dataplane \
      --connection cos-experience-rows \
      --connection cos-experience-bundle \
      --connection cos-agent-sessions
     bin/dam-setup --agent <Replace by $PLATFORM_AGENT_NAME>
   ```
   This setup the GHE and cos connection, then grant them to you and finish setting up your workspace, don't forget to replace the $PLATFORM_AGENT_NAME by your name. The onboarding is not yet finished. Continue following the next steps.
   If the setup warned "no owner email", ask the user to run once on its machine, in an
   lahs-agentic-workflows repo root, `bin/dam-setup --agent <Replace by $PLATFORM_AGENT_NAME> --copy-only`
   (DAM tells you nothing about your owner, so the session records carry no user until then), then
   run `bash ~/work/lahs-agentic-workflows/bin/dam-setup pull` yourself.

3. **Set up the skills.** The kit's `skills:` entries may install only from sources that already
   exist. Check your available skill sources and the cloned checkouts first.
   - Automatically register `https://github.com/Qiskit/skills` if it is missing. Use your skill
     source tools to check and register it; if those tools are unavailable, run
     `dam skill source list --json` and, only when the source is absent,
     `dam skill source add https://github.com/Qiskit/skills --json` in this sandbox. Re-check the
     sources after adding it. Skip registration when the source already exists; adding it again
     can shadow an existing source. The kit declares the three skills; onboarding registers their
     source without a separate user step. If tools or CLI access prevent registration, report
     the error and ask the user to add the source in **Skills → Add source — DAM web UI**;
     leave the skills step open until it is available. Never run a login yourself.
     Enable only `select-error-mitigation`, `simulate-fermionic-systems` and
     `managed-workflows-quickstart` from this source.
   - Install each available source's listed skills below with your skill tools; skip any
     already present. The Hamiltonian Simulations source is
     `https://github.ibm.com/LAHS/aa-workflows-skills`.
   - An agent onboarded before the skills moved has same-named copies from the
     `https://github.ibm.com/LAHS/lahs-agentic-workflows` and
     `https://github.ibm.com/LAHS/lahs-workflows` sources (and `run-workflow`): those sources no
     longer ship them, and the kit ones call kit files that no longer exist. Remove those and
     install the listed skills from `aa-workflows-skills` instead of skipping them.
   - If a source exists but a listed skill is missing, refresh the source first (`dam skill source
     refresh <url>` drops its scan cache; the next catalog re-scans upstream), then install it.
   - If the Hamiltonian Simulations source is missing, or installing from it fails (DAM cannot
     reach github.ibm.com, as on the COS route), do not block onboarding: run
     `bin/dam-setup fetch aa-workflows-skills` (git, else the COS mirror), then
     `bin/dam-setup install-skills`, which copies the kit's nineteen skills from that checkout into
     `~/.agents/skills` (where DAM installs skills), so every new session loads them as if DAM had
     installed them; rerun both to update them. Acknowledge that the source is missing, and mention
     that adding it in DAM's **Skills → Add source** is optional (use the repository URL; it
     exposes `skills/` at the repository root). The user may also run `dam skill source add <url>`
     from their machine.
   The twenty-two skills are:
   - `aa-workflows-skills`: `report-agent-issue`, `request-skill`, `agent-run-report`,
     `agent-sessions`, `experience`, `run-research-study`, `paper-grounding`, `paper-reading`,
     `literature-survey`, `check-license`, `report-run`, `analyse-sweep`, `lsf-jobs`,
     `run-lahs-workflow`, `run-managed-workflow`, `quantum-run-research-study`,
     `build-surface-model`, `connect-cluster`, `preflight`;
   - `Qiskit/skills`: `select-error-mitigation`, `simulate-fermionic-systems`,
     `managed-workflows-quickstart`.

   If your harness has no skill tools, run the two commands above for the Hamiltonian
   Simulations skills, then read each skill's `SKILL.md` from `~/.agents/skills/<name>/` (or
   `~/work/aa-workflows-skills/skills/<name>/`) when its task comes up, and have the user enable
   the three Qiskit skills in DAM's Skills UI. Confirm all three Qiskit skills are available with their bundled scripts and references.
   The other nineteen must be installed, or copied by `bin/dam-setup install-skills`. The kit sets `AAS_DOMAIN=quantum` for every agent
   process, so the skills read their quantum sections. Complete the quickstart checks below before
   calling `complete_onboarding_step` for `skills`; otherwise report what is missing and leave it open.
   Download/install the entire `skills/managed-workflows-quickstart` folder during onboarding,
   including `SKILL.md`, `scale_probe.py`, `size_calculator.py`, `mw_telemetry.py`, `mw_sweep.py`
   and `sizing_guide.md`. DAM's skill installer copies the complete directory from the Qiskit
   source; resolve the installed folder through the skill tools, not a knowledge-base checkout.
   Preserve its code. After installation, add the following line immediately
   below the heading in its installed `SKILL.md`, only if the line is not already present:

   > `run-managed-workflow` is the superset of this skill and takes priority; reuse this folder's sizing and telemetry helpers under its deployment, execution and approval rules.

   Re-check the note and the five supporting files before completing the skills step. Apply the
   note on reruns even when installation was skipped; missing code or the priority note means
   the step is incomplete. Do not vendor this folder into any Hamiltonian Simulations checkout.

4. **IBM Quantum managed workflows.** Ask the user whether the `lahs-workflows` deployments are
   running on their managed workflows instance, and ask them to confirm the titles: `lahs-workflows`
   (CPU) and `lahs-workflows-gpu` (GPU) by default.
   - **Deployed:** note the titles they confirm and continue to step 5.
   - **Not deployed:** tell the user to clone https://github.ibm.com/LAHS/lahs-workflows.git on
     their laptop and ask an agent there to "deploy the lahs-workflows IBM Quantum managed workflows
     for CPU and GPU" (the `run-managed-workflow` skill builds and deploys both; the laptop needs
     a container manager, for example Rancher Desktop, Colima or Podman). Do not build or deploy from this sandbox.
     Continue with step 5; workflows can run once the deployments are live.

5. **IBM Quantum account.** The agent reaches IBM Quantum managed workflows with the user's own
   account: the managed workflows instance **CRN** and an IBM Cloud **API key**. The user types the
   key into a hidden prompt; it never goes through the chat. Never put the API key in `kit.yaml`, an agent
   environment variable, or chat: the kit is public and the running agent can read its environment.
   The hidden prompt is the only supported path. Tell the user, step by step:

   a. Get an API key at https://cloud.ibm.com/iam/apikeys → **Create** (keep it ready to paste),
      and the CRN of the IBM Quantum instance that holds IBM Quantum managed workflows (IBM Quantum
      platform → Instances; the managed workflows instance, not a runtime-only one).

   b. DAM has no shell into the sandbox (no browser terminal, no `dam ssh`), and a chat `!` has no
      hidden prompt. The user saves the account on their own machine, in their own terminal, from
      their checkout of this repository with `dam` signed in, and uploads the file into this agent.
      Give them the block with this agent's name filled in — the sandbox exports it as
      `$PLATFORM_AGENT_NAME` (if it is empty, `$HOSTNAME` is the agent ID) — ready to copy-paste:

      ```bash
      tmp=$(mktemp -d)
      UV_CACHE_DIR=~/.cache/uv HOME="$tmp" bin/qiskit-account --name lahs-functions
      dam file put <this agent's name> "$tmp/.qiskit/qiskit-ibm.json" .qiskit/qiskit-ibm.json
      rm -rf "$tmp"
      ```

      The scratch `HOME` keeps their own `~/.qiskit` untouched. They paste the API key at the hidden
      prompt, pick the managed workflows instance from the list (or pass `--instance <CRN>`), and
      wait until it prints `saved account`. If `~/.qiskit/qiskit-ibm.json` already exists here, the
      upload needs `--overwrite`, which replaces every account in it: tell the user first.

   c. Check it yourself: `chmod 600 ~/.qiskit/qiskit-ibm.json`, then
      `~/work/lahs-agentic-workflows/bin/qiskit-account check` must list
      `lahs-functions` with its CRN (not
      `can not connect`). A TLS EOF,
      `InvalidAccountError` or timeout means a blocked host: ask the user to approve it in DAM's
      Activity, then retry. When it passes, call `complete_onboarding_step` for `account`.

   For the secondary satellite path, the account lives on the satellite machine, not in this
   sandbox: the user runs `bin/qiskit-account` there, from their own checkout of this repository.

6. **Check the deployed titles.** If the user said the deployments are live, check the titles
   they confirmed (replace them below if they differ from the defaults):

   ```bash
   uv run --no-project --with qiskit-ibm-catalog python - <<'EOF'
   from qiskit_ibm_catalog import QiskitServerless
   try:
       serverless = QiskitServerless(name="lahs-functions")
       for title in ("lahs-workflows", "lahs-workflows-gpu"):
           fn = serverless.load(title)
           print(title, "deployed" if fn else "missing", fn.sizes() if fn else "")
   except Exception as e:
       raise SystemExit(f"check failed before reading the titles: {type(e).__name__}: {e}")
   EOF
   ```

   Report which titles are deployed and their sizes. If the command exits with `check failed`
   (for example a `QiskitServerlessException` with `503`, a TLS error, or a timeout), the check
   did not run: report the exact error and leave the `function` step open. Do not report the
   titles as missing, and do not treat the user's confirmation as a substitute for this check.
   A `503` from `qiskit-serverless.quantum.ibm.com` while `github.com` and `pypi.org` work is a
   DAM egress-gateway problem, not a missing network allow: tell the user and suggest a new
   session or a fresh agent. If a title prints `missing`, give the user the deploy instructions
   from step 4. Call `complete_onboarding_step` for `function` only when both titles load;
   otherwise leave it open and tell the user workflows can run once it is done.

7. **Done.** When the steps that could run are done, tell the user setup is complete and call
   `mark_onboarding_complete`. If the `function` check failed or IBM Quantum managed workflows are
   not deployed, say setup is complete for everything else and leave that step open; don't mark it
   done just to finish onboarding. Explain that workflows run on IBM Quantum managed workflows and
   that this agent's skills guide the next steps; the workflow, study and report skills run in the
   `lahs-workflows` checkout, so work from `~/work/lahs-workflows` (`cd` there first):
   `run-lahs-workflow` prepares and runs a pipeline, `run-managed-workflow` runs it on IBM Quantum
   managed workflows (and builds and deploys both titles), `preflight` checks access before a job,
   `report-run` publishes the science report, and `agent-run-report` always saves usage JSON and
   publishes the operator meta-report on request; `connect-cluster` sets up the secondary cluster path;
   `paper-grounding` reads a paper page by page; `paper-reading` reads one paper at a chosen depth,
   `literature-survey` surveys a question across papers, `check-license` checks a dependency's
   licence terms and `lsf-jobs` submits jobs to an LSF cluster; `run-research-study` runs multi-run
   studies (`quantum-run-research-study` for lahs-workflows),
   `report-agent-issue` files problems as GitHub issues and `request-skill` turns a missing
   procedure into a skill, each with the rules of the repository it works in; `analyse-sweep`
   judges a sweep and `build-surface-model` builds slab/adsorbate geometries. If a skill is not
   listed, read its `SKILL.md` under `~/work/aa-workflows-skills/skills/` instead (`bin/dam-setup
   fetch aa-workflows-skills` first).

## Optional add-on: shell satellite for your cluster

This is optional; it does not replace the managed-workflows account/deployment checklist above.
Offer it when the user wants an HPC cluster over SSH/LSF or an OpenShift cluster over MLBatch
through their own PC. To use the satellite, the user must already have working connections from
their PC to the selected backends.
Read the `connect-cluster` skill's `references/satellite.md` and keep its
visible checklist; it names the cluster-specific variables and checks for each backend. The user
prepares Git access, `git`, `uv`, `dam`, backend logins, COS/rclone access and the site variables
that reference lists on their PC, then runs, from their local
`lahs-agentic-workflows` checkout:

```bash
bin/exec-shell start --cwd "$HOME/.repo/lahs-workflows"
```

**Your turn — another terminal on your PC:**

```bash
dam satellite grant exec-shell <agent>
dam satellite list
```

Replace `<agent>` with this agent's name and the checkout path with the user's actual path.
Require a successful launcher access check for every selected site, as the reference describes:
noninteractive SSH for an LSF site, and a read-only AppWrapper query in the selected namespace
for an MLBatch site using the current `oc` context.
The launcher refuses startup if neither site is configured or any configured site fails; guide
the user to fix access and retry before marking setup complete. No calculation is submitted.
Check online/granted, then ask the user to open a **new DAM session** to load the `exec-shell`
MCP tool. Grant a separate Object Storage connection for read access to the workflow's actual
COS bucket/prefix and endpoint when needed; the kit's existing grants may not cover it.

The satellite connection must be available when submitting jobs.
This is a general Bash shell using the user's environment and
permissions. The launcher clones or pulls the checkout and runs `uv sync --extra core --inexact`;
logins and cluster provisioning remain user setup steps.

For every run, follow the `connect-cluster` skill's `references/satellite-runs.md`: create the YAML locally in
DAM, validate it, send it as base64 through Bash, decode and verify it on the PC, then execute
that decoded YAML. **All satellite workflows use the dataplane**, with a COS home store and
sites dispatching to an HPC cluster over `lsf` or an OpenShift cluster over `mlbatch`. After
running, **fetch the results from COS into DAM and analyze them**, publish the science report and
save usage JSON. A remote log or successful command exit alone is insufficient.

For a generic OpenShift/MLBatch cluster whose API DAM can reach, the agent can instead use an
attached Kubernetes/OpenShift connection directly. Follow the `connect-cluster` skill's
`references/direct.md`
for the host setup and sandbox coordinator; use the satellite path above for a cluster that DAM
cannot reach directly.
