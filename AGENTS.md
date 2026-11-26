<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Repository Guidelines for Agents

These guidelines are the default conventions for working in this repository.
Explicit user instructions always take precedence and override them.

This file only adds what an agent needs on top of [CONTRIBUTING.md](./CONTRIBUTING.md),
which holds the layout, the validation steps, the licensing headers and the merge request
requirements. Read it first.

## Key directories

| Path | Contents |
| --- | --- |
| `charts/` | one Helm chart per folder, named after the chart: OAI RAN network functions, FlexRIC, xApps |
| `ci-scripts/` | syntax check, end-to-end test, cluster creation and chart publishing scripts |
| `lfn-cnti/` | CNTi Test Suite configuration and results of every network function |

In a chart, `values.yaml` holds the deployment and infrastructure settings and `config.yaml`
the network function configuration. Keep that split, see
[development expectations](./CONTRIBUTING.md#development-expectations).

## Commit guidelines

- Agents MUST NOT add a `Signed-off-by` or a `Co-authored-by` tag. Only humans can
  legally certify the Developer Certificate of Origin (DCO).
- Agents MUST add an `Assisted-by` tag, so that the evolving role of AI in the
  development process stays visible:

      Assisted-by: AGENT_NAME:MODEL_VERSION

  where `AGENT_NAME` is the AI tool or framework and `MODEL_VERSION` the exact model
  version used, for example:

      Assisted-by: Claude:claude-opus-5

- Do not write long, overwhelming commit messages.
- Keep each commit focused on one logical change, and on the charts it affects.
- Keep the subject concise, preferably no more than 72 characters.

## Documentation and release notes

Write so that a developer new to these charts can follow you; do not assume the reader
is an expert in the area you are writing about. Be clear, concise and specific.

- When you add, rename or remove a value, or change what a chart does, update that
  chart's `README.md` in the same commit, with a concrete example.
- For every feature or fix, add a one-line entry to a `## Pre-release` section at the top
  of [CHANGELOG.md](./CHANGELOG.md), creating it if it is missing. Mark changes that
  break existing values files with **Breaking**. The release commit renames that section
  to the version and date and bumps `version` in the affected `Chart.yaml` files.
- Keep the SPDX headers, see [license and headers](./CONTRIBUTING.md#license-and-headers).

## Tests

Run the checks of [local validation](./CONTRIBUTING.md#local-validation) that cover the
change, and report which ones ran, which were skipped and why. The merge request must list them.

### Syntax check: always

Run it for every change to a chart, from the repository root:

```bash
./ci-scripts/checkHelmChartSyntax.sh
```

It renders every chart under `charts/` with its default values, without a cluster, and
fails on the first chart that does not render. It only covers the default values: when
you add an option or a condition, also render the chart with that option set, for
example `helm template t charts/<chart> --set <value>=<x>`, and check the output.

### End-to-end test: when deployment behaviour changes

Run it when the change affects what gets deployed: templates, values, `config.yaml`,
networking, probes, the container command.

```bash
./ci-scripts/runE2ETests.py
```

It needs python3 with PyYAML, git, helm and kubectl, and a cluster you are allowed to
use. It deploys the OAI 5G core and FlexRIC, then the `gnb`, `f1` and `e1-f1` scenarios
with an NR-UE over the RF simulator, and checks signalling, the PDU session, traffic and
the xApp data. Run it both without and with `--multus` when the change touches
networking. Options and cluster setup are in [ci-scripts/README.md](./ci-scripts/README.md).

This really deploys to the cluster of the current kube context. Check that context
first, and do not run it against a cluster that carries other deployments without the
user's go-ahead.

Test on OpenShift when the change is specific to it (SCC, RBAC,
`kubernetesDistribution=Openshift`). If no OpenShift cluster is available, say so.

### CNTi Test Suite: security contexts, probes, resources, volumes, command

When a change touches any of these, rerun the certification of the affected charts and
update the results in `lfn-cnti/`:

```bash
./lfn-cnti/runCNTI.sh
```

See [lfn-cnti/README.md](./lfn-cnti/README.md) for the cluster it needs.

### FHI 7.2 charts

`duranta-oai-du-fhi72` and `duranta-oai-gnb-fhi72` need an O-RU, SR-IOV NICs and, for
LDPC offload, a GPU or an Intel FEC card, so neither the end-to-end test nor the CNTi
Test Suite covers them. Render them with the values for each option you touched, and
tell the user which hardware tests are still to be done.

## Actions that need explicit instructions

Agents must never push or update a remote or upstream branch, create a merge request,
publish charts (`ci-scripts/publishCharts.sh`), or post a comment, without being
explicitly asked to.
