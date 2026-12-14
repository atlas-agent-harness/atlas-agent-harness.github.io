---
name: atlas-project-bootstrap
description: Bootstrap an Atlas project on GitHub from a fresh machine, create private project repositories across organizations, attach existing product repositories, or resume and verify a workspace. For an unnamed project, immediately reply only “What project would you like to set up with Atlas?” and wait. Defer tool calls and progress updates until after that turn.
---

## Collect the project choices

If the user has not identified the project, your entire first reply is:

> What project would you like to set up with Atlas?

Once the project and owners are known, produce the entire proposed change list in the next substantive reply. If asked to echo back all creations or changes, show the plan immediately. Reuse earlier answers. Ask a single question only when you cannot present a useful proposal; otherwise state the assumption inside the proposal. If the owner is missing, propose the authenticated GitHub owner when appropriate.

For new project P, propose P-ws, P-knowledge-ws and P-telemetry-ws in the workspace organization, and P in the product organization. Avoid doubling an existing workspace suffix. Preserve explicit slugs, existing workspaces and journaled destinations. Default the local root to the operator's absolute home directory plus the project name unless another directory is specified.

When the operator requests separately owned data assets or supplies a data organization, include an optional data repository in the SAME approval sheet. Default to DATA_ORG/PROJECT-data and show its complete URL and absolute checkout under repos/. Honor an explicit slug. When no separate data destination was requested, omit it; do not add another setup question. For an existing shared dataset, propose attaching the verified repository. Never assume permission to publish the data or run the pipeline.

The product repository owns acquisition and transformation code. The optional data repository can hold dataset manifests, permitted small samples and versioned results. For large inputs and outputs, use immutable object locations and checksums in manifests. Useful lineage fields are source identifier, collection time, raw content hash, pipeline revision, output hash and schema version. Use the existing layout for attached repositories. Bootstrap pins the dataset version and writes its repository and checkout to project.toml under [data_assets]; ingestion and object storage configuration are separate operations.

Use read-only local and GitHub checks to resolve create versus attach before approval when possible. Propose attaching a readable existing product or creating a private product at a new destination. Show permissions errors and ambiguous 404s as uncertainty. If actual identity or action differs at execution, pause before making that change. Never commandeer an existing workspace or repurpose its journal.

Print one approval sheet: each repository's role, create/attach action, privacy for creations, complete HTTPS URL and absolute checkout path. Include the controller and journal paths, temporary tool checkouts, local init, component pins, commits/pushes, doctor and the fresh recursive clone. A single approval covers the stated actions. For preview only, stop after the sheet. Use exactly the approved arguments when resuming.

VPS output contract: show URLs literally and full absolute paths as copyable text. Do not hide destinations behind Markdown links or give relative-only paths, including in the completion report. Show each actual revision, a paste-ready launch command and whether live prompt capture has been demonstrated.

## Prepare the host

Use Bash on Linux, Git, GitHub CLI, and Python 3.11+. Resolve the workspace to an absolute path. Verify gh api user --jq .login, git var GIT_AUTHOR_IDENT and git var GIT_COMMITTER_IDENT. On shared accounts use the operator's gh profile and shell-scoped Git author and committer settings. Verify the login before deriving its numeric noreply address. Never print credentials. For Git HTTPS operations use the same profile: export GIT_CONFIG_COUNT=2, GIT_CONFIG_KEY_0=credential.helper, GIT_CONFIG_VALUE_0='', GIT_CONFIG_KEY_1=credential.helper and GIT_CONFIG_VALUE_1='!gh auth git-credential' in the setup shell if no injected Git configuration is already in use. Preserve existing settings when composing overrides. Ensure each requested existing repo is readable and the account can publish to the intended destinations.

Clone these two private HTTPS origins into a fresh temporary tools directory. Check out the listed commits detached and verify git rev-parse HEAD before executing them:

| Checkout | Origin | Commit |
|---|---|---|
| harness | https://github.com/atlas-agent-harness/harness.git | d1e55aa3420693145232be0b81a2ed8623d9241f |
| design | https://github.com/atlas-agent-harness/harness-design.git | 3b6e855f57b5139ed08b4a8fc2f3d5e717fa3f60 |

Use authenticated Git HTTPS clones so the harness origin recorded in the workspace is portable. For existing workspace checkout skip these bootstrap tools and use the controller pinned by that workspace.

## Provision

Set tools, root_slug, workspace, wiki_slug and telemetry_slug from the resolved inputs. Values are data: quote arguments and never evaluate user input as shell code.

```bash
mk="$tools/design/plugins/atlas-setup/bin/mk"
args=(project "$root_slug" --directory "$workspace" --harness "$tools/harness"
      --knowledge-repo "$wiki_slug" --telemetry-repo "$telemetry_slug")
# Append one flag per proposed product before preview; examples:
# args+=(--create-product "$new_product_slug")
# args+=(--attach-product "$existing_product_slug")
# args+=(--create-data "$new_data_slug")  # or --attach-data "$existing_data_slug"
"$mk" "${args[@]}" --plan
```

Include the product repo actions in the preview. Stop here for preview requests. For authorized creation, run the same command without --plan. The provisioner creates the private workspace, wiki and telemetry repos, pushes their initial state, and runs doctor. On interruption rerun with the original arguments and destination. Preserve its sibling .<workspace-name>.atlas-setup journal. Resolve mismatched intent or an unrelated name collision with the operator.

For an existing workspace, clone the specified root recursively into its chosen directory. For an existing checkout, verify its origin then run git submodule update --init --recursive with local edits preserved. From the root run tools/code-harness-v2/atlas-harness telemetry attach and doctor. Only add components requested by the operator.

## Verify the published workspace

For new workspaces the product flags seed or attach the products and publish the pins with the workspace. Do not create the same products a second time. For an existing workspace with an explicitly approved additional product, preserve local edits, verify its origin, register the new checkout, inspect the staged pin and publish that change independently.

Verify publication by recursively cloning the workspace root into a fresh temp directory, running telemetry attach and doctor there, and comparing component pins and origins. Report actual paths, repos, published revisions, and any failed steps. For daily work launch tools/code-harness-v2/atlas-harness agent in the original workspace. Have the operator review the hook in /hooks and submit a prompt before verifying live capture with doctor --session "$CODEX_THREAD_ID" in that session.

After successful provisioning, print the absolute receipt.txt path from the setup output. The private sibling setup directory retains repository revisions and the launch command across sessions.
