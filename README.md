# Hamiltonian Simulations on IBM Quantum hardware

This public starter kit is superseded by `distribution-starter-kit/` for agents running from a
distribution archive.
A DAM starter kit for running Hamiltonian simulation workflows on IBM Quantum hardware.

This repository is only the kit definition: [`kit.yaml`](kit.yaml) and
[`ONBOARDING.md`](ONBOARDING.md). The Hamiltonian Simulations skills come from the GitHub
Enterprise repository
[`aa-workflows-skills`](https://github.ibm.com/LAHS/aa-workflows-skills): `report-agent-issue`,
`request-skill`, `agent-run-report`, `agent-sessions`, `experience`, `run-research-study`,
`paper-grounding`, `paper-reading`, `literature-survey`, `check-license`, `report-run`,
`analyse-sweep`, `lsf-jobs`, `run-lahs-workflow`, `run-managed-workflow`,
`quantum-run-research-study`, `build-surface-model`, `connect-cluster`, `preflight`. Each
skill's own scripts ship with it; the kit and pipeline commands they call come from the
knowledge bases
[`lahs-agentic-workflows`](https://github.ibm.com/LAHS/lahs-agentic-workflows) and
[`lahs-workflows`](https://github.ibm.com/LAHS/lahs-workflows).

Three additional skills come from [`Qiskit/skills`](https://github.com/Qiskit/skills):
`select-error-mitigation`, `simulate-fermionic-systems` and `managed-workflows-quickstart`.

Onboarding downloads the complete `managed-workflows-quickstart` folder, including its sizing
and telemetry code, and adds a note to the installed skill: `run-managed-workflow` is its
superset and takes priority. The folder is not vendored in this knowledge base.

## What it sets up

In its first session, the agent:

1. clones `lahs-agentic-workflows` into `~/work/lahs-agentic-workflows`;
2. runs `~/work/lahs-agentic-workflows/bin/dam-setup setup`, which updates that checkout, clones
   `lahs-workflows` into `~/work/lahs-workflows`, and installs the minimal tooling environment;
3. checks access — GitHub Enterprise *or* the read-only COS mirror (`s3://hs-distributions-bucket/hamiltonian-simulations-kit/` on `s3.us-south.cloud-object-storage.appdomain.cloud`);
4. automatically registers the `https://github.com/Qiskit/skills` source if missing and installs its three declared skills;
   installs the other nineteen from the `aa-workflows-skills` source, or, when that source is
   missing or DAM cannot reach github.ibm.com, fetches its checkout (`bin/dam-setup fetch
   aa-workflows-skills`) and copies them into `~/.agents/skills` (`bin/dam-setup install-skills`),
   so new sessions load them;
5. guides you through saving your IBM Quantum account (managed workflows instance CRN and API key), saved on
   your own machine and uploaded into the agent with `dam file put`;
6. confirms that the `lahs-workflows` IBM Quantum managed workflows are deployed.

The kit presets `LAHS_SITE=dam`, so a workflow YAML needs no per-site setting here. A YAML with
no `dam` site still needs `--site local` on `bin/dam-workflow` (`plan`/`fetch`/`orchestrate`),
since dropping the flag selects `dam` from that preset.

The kit declares these skills:

- the nineteen above from `aa-workflows-skills`;
- `select-error-mitigation`, `simulate-fermionic-systems`, `managed-workflows-quickstart` from `Qiskit/skills`.

If the platform did not install them at creation, onboarding installs them from the two sources;
onboarding automatically registers the Qiskit source if missing. If the `aa-workflows-skills`
source is missing, `bin/dam-setup install-skills` copies its skills from the fetched checkout
into `~/.agents/skills`, where new sessions load them, so adding that source is optional. The kit sets `AAS_DOMAIN=quantum` (and `bin/dam-setup setup` for the sandbox's shells),
so the skills read their quantum sections.

## Optional shell satellite

For an HPC cluster over SSH/LSF or an OpenShift cluster over MLBatch, onboarding also explains
how to start `exec-shell` on your PC, grant it to the agent and load its MCP tool in a new
session. The `connect-cluster` skill covers the cluster-specific settings and checks. Keep the PC
awake, connected and running the satellite during submission; afterward backend jobs continue
without the MCP server. Managed workflows remains the default and its setup is still required.

Every satellite workflow uses the COS dataplane: the agent creates and validates YAML locally,
transfers it as base64, decodes and executes that file on the PC, then fetches COS results into
DAM for analysis and reporting. See [onboarding](ONBOARDING.md#optional-add-on-shell-satellite-for-your-cluster).

## Before you start

- Access to the Hamiltonian Simulations knowledge bases and `aa-workflows-skills` — either via `github.ibm.com` (GitHub Enterprise) *or* the read-only COS mirror `hs-distributions-bucket/hamiltonian-simulations-kit` on `s3.us-south.cloud-object-storage.appdomain.cloud`.
- An IBM Quantum account with a managed workflows instance (its CRN and an IBM Cloud API key).
- The `lahs-workflows` (CPU) and `lahs-workflows-gpu` (GPU) IBM Quantum managed workflows deployed. If they are
  not deployed, onboarding explains how to deploy them from a `lahs-workflows` checkout.

The API key is typed into a hidden prompt in the agent's terminal. Never put an API key,
CRN-plus-key pair, or cluster credentials in this repository.

## Use it

Create an agent from the **Hamiltonian Simulations** kit (`hs-workflows-runner`) and follow its first-session onboarding.

The Qiskit skill source is registered automatically during onboarding; an existing source is reused.
If registration fails because the agent lacks tools or CLI access, onboarding asks you to add it
under **Skills → Add source** in DAM.

This kit is public metadata only. It contains no pipeline code, scripts, skills, cluster
configuration, or credentials.
