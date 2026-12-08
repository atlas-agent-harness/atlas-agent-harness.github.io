---
name: atlas-project-bootstrap
description: Bootstrap an Atlas project on GitHub from a fresh machine, create private project repositories across organizations, attach existing product repositories, or resume and verify a workspace. For an unnamed project, immediately reply only “What project would you like to set up with Atlas?” and wait. Defer tool calls and progress updates until after that turn.
---

## Collect the project choices

If the user has not identified the project, your entire first reply is:

> What project would you like to set up with Atlas?

End the turn and wait. Use the user's words to identify the project. Never infer its name from the current directory. If the project is already clear, start with the next missing choice.

During discovery, send only one short question per turn. Wait for the answer before choosing the next question. Skip every detail the user has already supplied, including details volunteered in response to a different question. Omit preambles, process explanations, tables and questionnaires during discovery.

Track the following privately as the conversation progresses. Establish the workspace destination and its full GitHub slug. For each product, resolve whether to create or attach it, its OWNER/NAME and its checkout under repos/. Use the repo name for the checkout unless it collides or the user requests another name. Resolve each repo owner independently. The proposed private wiki and telemetry defaults are the full workspace slug with -knowledge and -telemetry appended. Show defaults in the destination summary so the user can change them. Keep role slugs distinct. Resolve ambiguous identity or recovery choices one at a time when relevant. Include shared engineering knowledge when requested.

Once the destinations are known, show one combined summary with the absolute workspace path, each full OWNER/NAME, its create or attach action, visibility for new repos, and local checkout paths. For setup, finish with “Should I proceed with these destinations?” and wait for explicit approval of that summary. If a destination changes, show the revised summary and wait again. For a preview request, stop after the summary. Only begin provisioning or attaching after approval, then verify the workspace as described below.

## Prepare the host

Use Bash on Linux, Git, GitHub CLI, and Python 3.11+. Resolve the workspace to an absolute path. Verify gh api user --jq .login, git var GIT_AUTHOR_IDENT and git var GIT_COMMITTER_IDENT. On shared accounts use the operator's gh profile and shell-scoped Git author and committer settings. Verify the login before deriving its numeric noreply address. Never print credentials. For Git HTTPS operations use the same profile: export GIT_CONFIG_COUNT=2, GIT_CONFIG_KEY_0=credential.helper, GIT_CONFIG_VALUE_0='', GIT_CONFIG_KEY_1=credential.helper and GIT_CONFIG_VALUE_1='!gh auth git-credential' in the setup shell if no injected Git configuration is already in use. Preserve existing settings when composing overrides. Ensure each requested existing repo is readable and the account can publish to the intended destinations.

Clone these two private HTTPS origins into a fresh temporary tools directory. Check out the listed commits detached and verify git rev-parse HEAD before executing them:

| Checkout | Origin | Commit |
|---|---|---|
| harness | https://github.com/atlas-agent-harness/harness.git | c0b3c072f25e52884e98db489b1decb844256571 |
| design | https://github.com/atlas-agent-harness/harness-design.git | 1c2e008f733110cedad666bd35a190a45eeb9f22 |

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
