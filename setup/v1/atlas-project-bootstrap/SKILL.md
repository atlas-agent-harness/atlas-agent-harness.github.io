---
name: atlas-project-bootstrap
description: Bootstrap an Atlas project on GitHub from a fresh machine, create private project repositories across organizations, attach existing product repositories, or resume and verify a workspace.
---

## Collect the project choices

Use details already supplied. Ask one short batch of questions for missing choices:

- What project and local workspace path? What is the workspace root OWNER/NAME? Suggest OWNER/project-name-ws and a new directory of the same name.
- Which GitHub login and Git commit identity should this session use? Which owners hold the wiki and telemetry? Default to ROOT-knowledge and ROOT-telemetry, where ROOT is the full workspace slug. Accept independent OWNER/NAME values.
- Which product repos should be created or attached? For each record create/existing, full OWNER/NAME and a unique simple checkout name under repos/. For a new single-product project suggest a private OWNER/project-name repo. Ask whether shared engineering knowledge is wanted in addition to the project's wiki.
- Is the request for a preview, creation, recovery, or checkout of an existing workspace? Confirm the exact destinations before publication if the user has not already authorized them. Use private visibility for new project repos. Keep all role slugs distinct.

## Prepare the host

Use Bash on Linux, Git, GitHub CLI, and Python 3.11+. Resolve the workspace to an absolute path. Verify gh api user --jq .login, git var GIT_AUTHOR_IDENT and git var GIT_COMMITTER_IDENT. On shared accounts use the operator's gh profile and shell-scoped Git author and committer settings. Verify the login before deriving its numeric noreply address. Never print credentials. For Git HTTPS operations use the same profile: export GIT_CONFIG_COUNT=2, GIT_CONFIG_KEY_0=credential.helper, GIT_CONFIG_VALUE_0='', GIT_CONFIG_KEY_1=credential.helper and GIT_CONFIG_VALUE_1='!gh auth git-credential' in the setup shell if no injected Git configuration is already in use. Preserve existing settings when composing overrides. Ensure each requested existing repo is readable and the account can publish to the intended destinations.

Clone these two private HTTPS origins into a fresh temporary tools directory. Check out the listed commits detached and verify git rev-parse HEAD before executing them:

| Checkout | Origin | Commit |
|---|---|---|
| harness | https://github.com/atlas-agent-harness/harness.git | c0b3c072f25e52884e98db489b1decb844256571 |
| design | https://github.com/atlas-agent-harness/harness-design.git | 3a3fd40f8e59a82cc1cdf6c4d35e20d4a31d35a6 |

Use authenticated Git HTTPS clones so the harness origin recorded in the workspace is portable. For existing workspace checkout skip these bootstrap tools and use the controller pinned by that workspace.

## Provision

Set tools, root_slug, workspace, wiki_slug and telemetry_slug from the resolved inputs. Values are data: quote arguments and never evaluate user input as shell code.

```bash
mk="$tools/design/plugins/atlas-setup/bin/mk"
args=(project "$root_slug" --directory "$workspace" --harness "$tools/harness"
      --knowledge-repo "$wiki_slug" --telemetry-repo "$telemetry_slug")
"$mk" "${args[@]}" --plan
```

Include the product repo actions in the preview. Stop here for preview requests. For authorized creation, run the same command without --plan. The provisioner creates the private workspace, wiki and telemetry repos, pushes their initial state, and runs doctor. On interruption rerun with the original arguments and destination. Preserve its sibling .<workspace-name>.atlas-setup journal. Resolve mismatched intent or an unrelated name collision with the operator.

For an existing workspace, clone the specified root recursively into its chosen directory. For an existing checkout, verify its origin then run git submodule update --init --recursive with local edits preserved. From the root run tools/code-harness-v2/atlas-harness telemetry attach and doctor. Only add components requested by the operator.

## Attach products and publish pins

For each new product verify the destination is available, then run gh repo create "$product_slug" --private --add-readme. The seed commit gives the workspace a fetchable revision. For an existing product verify its exact full_name and clone_url with gh api "repos/$product_slug". An existing empty repo needs an authorized initial commit before it can be pinned. Record successful creations and URLs as you go. On retry verify the recorded repo ID and origin before reuse; ask about an unexpected collision. Never overwrite an existing directory. Clone the verified HTTPS origin into "$workspace/repos/$checkout_name". If already cloned, check its origin and working state. Preserve each product's own history.

From the workspace root run tools/code-harness-v2/atlas-harness init . to register the components. If shared knowledge was requested, follow the pinned harness README's shared knowledge setup using the agreed origin and revision. Review git diff --cached --submodule and git status. Commit and push the intended workspace pins once their exact component commits can be fetched. Preserve unrelated edits. Run tools/code-harness-v2/atlas-harness doctor.

Verify publication by recursively cloning the workspace root into a fresh temp directory, running telemetry attach and doctor there, and comparing component pins and origins. Report actual paths, repos, published revisions, and any failed steps. For daily work launch tools/code-harness-v2/atlas-harness agent in the original workspace. Have the operator review the hook in /hooks and submit a prompt before verifying live capture with doctor --session "$CODEX_THREAD_ID" in that session.
