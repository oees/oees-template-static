# Deploy runbook: static site

For the OEES tech team. The marketing owner sends a zip that `make package` built. You import it into a repository, review it, and merge. **The merge is the deploy, and not merging is the veto.**

Each step says if it is **READ-ONLY** or if it **CHANGES** something. A step with a command also has one of these labels:

- _Ran on <date>_: the command ran in this form at the first `oees-template` launch, on 30 November and 1 December 2026. That site was not a static site, so the label proves the command, not the whole static flow.
- _Not yet run: verify once_: nobody has run the command in this form. Run it once, and record the result in `HANDOFF.md`, before you rely on it.

Never put a token or a password on a command line, in a file or in the chat. An agent asks before each **CHANGES** step that is visible outside the laptop. An agent never merges or approves a pull request.

## How the deploy works

- One App Platform app per site, named `<site>-prod`, in region `ams`. It holds no secrets.
- App Platform deploys every push to `main` by itself (`deploy_on_push: true`), through the DigitalOcean GitHub app. There is no deploy workflow in `.github/`.
- `main` changes only through a pull request. The ruleset of `main` (step 1.1) is the only gate before production. A pull request runs `ci`: `make check` and the gitleaks `secrets` job.
- App Platform keeps its own copy of the app spec. You create the app from `.do/app.yaml` once (step 1.8). A later change to `.do/app.yaml` reaches the app only when you apply it (section 2).
- Never change the app only in the DigitalOcean console. Put the change in `.do/app.yaml` in a pull request, then apply it.
- Every `doctl` command runs in the `doctl` context of the `oees` team (section 0).

## 0. The `doctl` context

Do this once on each laptop. It changes only your local `doctl` configuration. Do these steps yourself, in your own terminal. An agent does not do them.

1. **CHANGES** (local only) — Choose one way to sign in:
   - **Browser sign-in** (first choice): `doctl auth login --context oees`. No token reaches the terminal. The help of `doctl` 2.0 offers it. _Not yet run: verify once that it works with the `oees` team._
   - **A token at a hidden prompt.** In the DigitalOcean console, switch to the `oees` team. Open **API**, then **Tokens**. Create a token with a short expiry, for example 7 days. Then run `doctl auth init --context oees`. Paste the token only at its hidden prompt, never at the shell prompt. _Ran on 1 December 2026._

2. **CHANGES** (local only) — Switch to the context, and check the team. Record the `doctl` version: the commands in this runbook ran on `doctl` 2.0. _Ran on 1 December 2026._

   ```bash
   doctl version
   doctl auth switch --context oees
   doctl account get -o json | jq .team
   ```

If a token reaches a shell prompt, the shell history, a terminal scrollback or the chat, do these steps in order:

1. Revoke the token in the console now.
2. Close the terminal pane or tab that holds the token. zsh can write the line to the history when the shell exits. Closing the pane also clears its tmux scrollback.
3. Open a new tab, and run `sed -i '' '/dop_v1_/d' ~/.zsh_history`. An agent does not edit the shell history.
4. In the new tab, run `grep -c dop_v1_ ~/.zsh_history`. It prints only a count, and it must print 0. If not, do steps 2 and 3 again.
5. Sign in again with step 1.

_On 1 December 2026, the history still held 1 token line after the `sed`. The count of step 4 found it._

An agent runs its commands in its own terminal tab. It never reads a tab where a person typed a secret: the output of that tab holds the scrollback.

After the launch, remove the context with `doctl auth remove --context oees`, and revoke the token. _Not yet run: verify once._

## 1. First import of a new site

Before you start, read `HANDOFF.md`: **Blocks the launch** first, then **Decisions to check**, then the rest.

1. **CHANGES** — Create the repository and protect `main`. Do these steps in this order. The ruleset of the repository requires a pull request, so it can refuse the push that creates `main`. So `main` gets the import commit first, and the ruleset of the repository comes next. The `oees` org ruleset `baseline-main` applies from the start, so choose who does step 1.1.4 before you start. No app exists yet, so no push deploys.
   1. **CHANGES** (local only) — Record the zip as it came. Unzip it into a new, empty folder that you keep until the launch. Commit the tree unchanged as the first commit on `main`, before any change. _The import ran on 30 November 2026. The `grep` line is new: it prints nothing on the template tree._

      ```bash
      mkdir <site>-import
      unzip <site>-<stamp>.zip -d <site>-import
      cd <site>-import/<site>
      git init -b main
      git add -A
      git ls-files | grep -v '^\.claude/' | grep -iE '(^|/)\.env$|\.pem$|\.key$|secret|gitleaks'   # must print nothing
      git commit -m "Import <site> from marketing"
      ```

      The `grep` leaves out `.claude/`, because the generated rule `.claude/rules/secrets.md` always matches. It also finds a `.gitleaks.toml` or a `.gitleaksignore`. Such a file in the zip can hide a secret from gitleaks.

      Then scan the import commit with gitleaks, before anything reaches GitHub. This needs Docker on the laptop. Use the image of the `secrets` job in `.github/workflows/ci.yml` of the template, with its digest. Do not take the image from the zip: nobody has reviewed the zip yet. `--redact` keeps the secret out of the output. _Not yet run: verify once._

      ```bash
      docker run --rm --volume "$PWD:/repo" \
        ghcr.io/gitleaks/gitleaks:v8.30.1@sha256:c00b6bd0aeb3071cbcb79009cb16a60dd9e0a7c60e2be9ab65d25e6bc8abbb7f \
        git --no-banner --redact --verbose /repo
      ```

      The last line must say `no leaks found`. If gitleaks finds a leak, do not push. Do these steps in order:
      1. Rotate the secret now.
      2. Tell the owner which file holds the secret. Ask for a clean zip.
      3. Start this step again in a new, empty folder. The git history of the old folder holds the secret, so delete the old folder. An agent asks before it deletes it.

      The `secrets` job of CI scans the import commit again on GitHub (step 6 below).

   2. **CHANGES** — Create the empty repository. Do not add a README, a licence or a `.gitignore`. _Ran on 30 November 2026._

      ```bash
      gh repo create oees/<site> --private
      ```

   3. **CHANGES** — Allow rebase merges only. _Ran on 30 November 2026._

      ```bash
      gh api --method PATCH repos/oees/<site> \
        -F allow_merge_commit=false -F allow_squash_merge=false -F allow_rebase_merge=true
      ```

   4. **CHANGES** — Push `main`. It holds only the import commit. The `oees` org ruleset `baseline-main` applies to `main` before this push, and it requires a pull request. Org admins and one team can bypass it. So an org admin or a member of that bypass team does this push. _Ran on 30 November 2026, by an account that can always bypass `baseline-main`. Not yet run by a person who cannot bypass it: verify once._

      If GitHub refuses the push with `GH013: Repository rule violations found for refs/heads/main`, nothing reached GitHub. Do not change a ruleset. Do not ask for a bypass for your own account. Ask an org admin or a member of the bypass team to do steps 1.1.1 and 1.1.4 with the same zip, in their own folder. Your local `main` then has a different import commit. So clone `oees/<site>` into a new folder, and continue there at step 1.1.5.

      ```bash
      git remote add origin git@github.com:oees/<site>.git
      git push -u origin main
      ```

   5. **CHANGES** — Create the ruleset of `main`. The `oees` org ruleset `baseline-main` also applies to `main`, so read **Who approves** (below) first. _Ran on 30 November 2026, with the `image` check of `oees-template`. A static site has only `check` and `secrets`._

      ```bash
      gh api --method POST repos/oees/<site>/rulesets --input - <<'EOF'
      {
        "name": "main",
        "target": "branch",
        "enforcement": "active",
        "bypass_actors": [],
        "conditions": {"ref_name": {"include": ["refs/heads/main"], "exclude": []}},
        "rules": [
          {"type": "deletion"},
          {"type": "non_fast_forward"},
          {"type": "pull_request", "parameters": {
            "required_approving_review_count": 1,
            "dismiss_stale_reviews_on_push": false,
            "require_code_owner_review": false,
            "require_last_push_approval": false,
            "required_review_thread_resolution": false,
            "allowed_merge_methods": ["rebase"]
          }},
          {"type": "required_status_checks", "parameters": {
            "strict_required_status_checks_policy": true,
            "required_status_checks": [{"context": "check"}, {"context": "secrets"}]
          }}
        ]
      }
      EOF
      ```

      The ruleset requires a pull request with one approval, the `ci` checks `check` and `secrets`, and a branch that is up to date. It blocks force pushes and deletions. Nobody can bypass it, admins included: every push to `main` deploys.

   6. **READ-ONLY** — Check the merge methods, the ruleset, and the `ci` run of the push. On a push to `main`, the `secrets` job scans the whole history. A pull request scans only its own commits. So this run is the only scan of the import commit on GitHub. _The first two commands ran on 30 November 2026. The last two are not yet run: verify once._

      ```bash
      gh api repos/oees/<site> --jq '{allow_merge_commit, allow_squash_merge, allow_rebase_merge}'
      gh api repos/oees/<site>/rulesets
      RUN_ID="$(gh run list --repo oees/<site> --branch main --workflow ci --limit 1 --json databaseId --jq '.[0].databaseId')"
      gh run watch "$RUN_ID" --repo oees/<site> --exit-status
      ```

      If `secrets` fails, stop. Do not scrub the history of `main`: that needs a force push, and the ruleset blocks it. The repository holds only the import commit, and no app exists yet. So start the repository again. Do these steps in order:
      1. **CHANGES** — Rotate the secret now. GitHub can restore a deleted repository for 90 days, so the rotation comes first.
      2. **CHANGES** — Ask an org admin for explicit permission to delete `oees/<site>`. With that permission, a person with admin rights on the repository deletes it. An agent never deletes it. `gh repo delete` asks you to type the name of the repository. _Not yet run: verify once._

         ```bash
         gh auth refresh -h github.com -s delete_repo
         gh repo delete oees/<site>
         ```

      3. Tell the owner which file holds the secret. Ask for a clean zip.
      4. Start again at step 1.1.1, in a new, empty folder.

      If only `check` fails, continue: you fix the cause on the import branch.

   7. **CHANGES** — Give the DigitalOcean GitHub app access to `oees/<site>`. Do this in the GitHub settings of the `oees` organisation, under the installed GitHub apps.

2. **CHANGES** (local only) — Start the import branch. Your fixes go on it. The pull request then shows only your changes, and marketing's tree stays on `main` as it came.

   ```bash
   git switch -c import/<yyyy-mm-dd>
   ```

3. **READ-ONLY** — Review:
   - `HANDOFF.md`: every item under **Blocks the launch** and **Decisions to check**.
   - The owner's work against the template. `TEMPLATE_VERSION` names the version that the owner started from. If the template `main` has a later version, the diff also shows the template changes since then. _Not yet run: verify once._

     ```bash
     git fetch git@github.com:oees/oees-template-static.git main
     git diff --stat FETCH_HEAD main
     git diff FETCH_HEAD main -- .do .github Makefile vite.config.ts package.json scripts
     ```

   - In that diff, every change to `.do/`, `.github/`, `Makefile`, `vite.config.ts`, `package.json` and `scripts/`. A new workflow that deploys is a reason to veto.
   - The agent configuration: `uvx --from git+https://github.com/oees/agents@v1.0.0 oees-agents check`. It fails if someone edited the generated rules.

4. **CHANGES** (local only) — Fix what the owner could not know, on the import branch, and commit:
   - In `.do/app.yaml`: `name: <site>-prod` and `github.repo: oees/<site>`.
   - In `.oees-agents.toml`: the `[project]` name and description. Then run `uvx --from git+https://github.com/oees/agents@v1.0.0 oees-agents update` and commit the result.

5. **CHANGES** — Push the branch, and open a pull request into `main`. Wait until `check` and `secrets` are green. If a check fails, read its log, fix the cause on the branch, and push again. _Not yet run in this form: verify once. The first site ran the same commands with its own names._

   ```bash
   git push -u origin import/<yyyy-mm-dd>
   gh pr create --repo oees/<site> --base main --head import/<yyyy-mm-dd> \
     --title "Prepare <site> for the launch" --body "HANDOFF.md lists what to review."
   gh pr checks import/<yyyy-mm-dd> --repo oees/<site> --watch
   ```

6. **READ-ONLY** — `doctl apps spec validate .do/app.yaml` _Ran on 1 December 2026._
7. **CHANGES** — When `check` and `secrets` are green and a second person approved, a human merges with rebase (**Who approves**, below). No app exists yet, so nothing deploys. To veto, request changes or close the pull request, and tell the owner what to change.
8. **CHANGES** — Create the app from the merged `main` only. App Platform builds `main` and deploys it. From now on, each merge deploys. The output gives the app ID. _Ran on 1 December 2026._

   ```bash
   git fetch origin && git switch main && git merge --ff-only origin/main
   git log -1 --oneline   # the last commit of the pull request
   doctl apps create --spec .do/app.yaml --format ID,Spec.Name,DefaultIngress,Created
   ```

9. **READ-ONLY** — Read the first deployment. The default ingress stays empty until a deployment succeeds. _Ran on 1 December 2026._

   ```bash
   doctl apps list-deployments APP_ID --format ID,Cause,Phase,Progress,Updated
   doctl apps logs APP_ID site --type build --deployment DEPLOYMENT_ID
   doctl apps get APP_ID --format ID,DefaultIngress,ActiveDeployment.ID
   ```

   The newest deployment must be `ACTIVE`. A build error is a real defect: read the build log, and fix the cause in a pull request. Then do the smoke test (section 5) on the default ingress host.

### Who approves

Two rulesets apply to `main`. _Read with `gh api` on 2 December 2026._

- The ruleset of the repository (step 1.1): one approval, the checks `check` and `secrets`, and no bypass. With it, nobody can merge without the approval of a second person, not even an org admin.
- The `oees` org ruleset `baseline-main`. It requires one approval, a review from a code owner (only for files that a `CODEOWNERS` file names), an approval after the last push, resolved threads and a linear history. It allows rebase merges only. A push after an approval dismisses that approval. Org admins and one team can bypass it.

GitHub never lets the author approve their own pull request. The approver must not be the last person who pushed.

The org has not decided who approves when one tech person does the whole import (decision O-2 in the template backlog of the `oees-web-infra` skill). Until it decides:

1. Name a second tech reviewer before the zip arrives. This is the normal path.
2. If no second reviewer exists, an org admin can merge alone. First, in a separate **CHANGES** step, set the approvals of the repository ruleset to 0. The last command must print 0. If GitHub refuses the body, send the JSON of step 1.1 again with 0 approvals.

   ```bash
   RID="$(gh api repos/oees/<site>/rulesets --jq '.[] | select(.source_type == "Repository" and .name == "main") | .id')"
   gh api "repos/oees/<site>/rulesets/$RID" \
     | jq --argjson n 0 '{rules: [.rules[] | if .type == "pull_request" then .parameters.required_approving_review_count = $n else . end]}' \
     | gh api --method PUT "repos/oees/<site>/rulesets/$RID" --input -
   gh api "repos/oees/<site>/rulesets/$RID" --jq '.rules[] | select(.type == "pull_request") | .parameters.required_approving_review_count'
   ```

   Then the admin merges with `gh pr merge <number> --repo oees/<site> --rebase --admin`. This bypasses `baseline-main`. The repository ruleset has no bypass, so its checks still apply.

3. Treat this as an exception, not as the default. While the approvals are at 0, an org admin can merge alone, and each merge deploys to production. So close the exception in the same session:
   1. **CHANGES** — Right after the last admin merge, run the commands of item 2 with `--argjson n 1`. The last command must print 1. If GitHub refuses the body, send the JSON of step 1.1 again: it has 1 approval.
   2. Write the reason, the ruleset change, the pull request numbers and the date of the reset under **Approvals** in `HANDOFF.md`.
   3. If the approvals must stay at 0 after this session, write that under **Blocks the launch** in `HANDOFF.md`. Give it an owner and a date to set the approvals back to 1.

_On the first `oees-template` site, the repository admin set the approvals to 0 with a PUT of the full JSON, and merged with `--admin`. This ran on 30 November and 1 December 2026. The `jq` form above is not yet run: verify once._

## 2. Change the app configuration

A merged change to `.do/app.yaml` does not change the app by itself. After the merge:

1. **READ-ONLY** — Compare the live spec with the file:

   ```bash
   doctl apps spec get APP_ID > /tmp/<site>-live.yaml
   diff /tmp/<site>-live.yaml .do/app.yaml
   ```

2. If the diff shows more than the change in the pull request, someone changed the app in the console. Bring that change into `.do/app.yaml` in a pull request first.
3. **READ-ONLY** — `doctl apps spec validate .do/app.yaml`
4. **CHANGES** — `doctl apps update APP_ID --spec .do/app.yaml`. This replaces the whole configuration of the app, and deploys it.

## 3. A domain

Use a DNS-only record by default: in Cloudflare, the grey cloud. The template has no tested setup for the Cloudflare proxy.

1. Agree the hostname with the owner. Find the person who can edit the DNS zone of the domain.
2. **READ-ONLY** — Check if the record already exists. Ask the authoritative nameservers of the zone first, then the public resolvers. Never call a record wrong from a recursive answer only: it can be an old cached state. _Ran on 1 December 2026._

   ```bash
   dig +short NS <zone>
   dig +short +norecurse A <name> @<each nameserver>
   dig +short A <name> @1.1.1.1
   dig +short A <name> @8.8.8.8
   ```

3. **CHANGES** — Add the `domains:` block to `.do/app.yaml` in a pull request. After the merge, apply it as in section 2.
4. **CHANGES** — In Cloudflare, open the zone, then **DNS**. Add one record. _Not yet run: verify once. On the first site, the record already existed._
   - Type: `CNAME`.
   - Name: the name of the site. For the apex, use `@`: Cloudflare flattens a CNAME at the apex.
   - Target: the default ingress host of the app (step 1.9), without `https://`. This host exists only after a deployment succeeds.
   - Proxy status: **DNS only** (grey cloud).

5. **READ-ONLY** — Wait until App Platform shows the domain as active, with its certificate. Then `curl -s -o /dev/null -w '%{http_code}\n' https://<domain>/` must print 200. _Ran on 1 December 2026 on `/healthz`, a path that a static site does not have._
6. **READ-ONLY** — Know the negative cache. A resolver that asked before the record existed keeps "not found" for up to the SOA minimum of the zone. The SOA minimum is the 7th field of this answer. _Ran on 1 December 2026._

   ```bash
   dig +short SOA <zone> @<a nameserver>
   ```

   Before you tell people that the site is live, check it from 1.1.1.1 and 8.8.8.8, and do the smoke test (section 5) on the domain. Then tell the owner, in plain words: "If the site does not open yet, wait <the SOA minimum> or restart the computer." Never ask the owner to open a terminal. On your own Mac, you can clear the cache with `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` (_ran on 1 December 2026_). A browser can have its own DNS cache too: restart it.

If a site must use the Cloudflare proxy, it needs a separate review. Check at least these items:

- SSL is Full (strict).
- Rocket Loader, Email Obfuscation and every script injection are off.
- No cache rule covers HTML.

## 4. Later rounds

The owner continues from the last zip that they have, not from `main`. So the changes that you make on `main` are not in their copy.

- After each merge, send the owner a zip of `main` to continue from. _Not yet run: verify once._

  ```bash
  git archive --format=zip --prefix=<site>/ -o <site>-main.zip main
  ```

- Import each new zip on a new branch from `main`. The pull request then shows only the owner's new work:

  ```bash
  IMPORT="$(mktemp -d)"
  unzip <site>-<stamp>.zip -d "$IMPORT"
  git switch main && git pull
  git switch -c import/<yyyy-mm-dd>
  rsync -a --delete --exclude .git "$IMPORT/<site>/" ./
  git add -A && git commit -m "Import <site> from marketing"
  ```

  Before the push, scan the branch with the `docker run` command of step 1.1.1. The last line must say `no leaks found`. If gitleaks finds a leak, do not push. Rotate the secret, and ask the owner for a clean zip. Then start the import again on a new branch. _Not yet run: verify once._

  ```bash
  git push -u origin HEAD
  ```

  Open a pull request into `main`, and review it as in step 1.3. In the review, look for lines that the import removes. An import from an old copy undoes your changes, for example the `domains:` block.

- After the merge, do the smoke test (section 5).

## 5. Smoke test

Do this after each deploy: on the default ingress host after the first deploy, and on the domain when it is active. _Not yet run on a static site: verify once._

1. **READ-ONLY** — Each page answers 200. Take the paths from **Pages** in `HANDOFF.md`. An unknown path must answer 404 and show the `404.html` of the site.

   ```bash
   SITE=https://<host>
   for path in / <the other pages>; do
     curl -s -o /dev/null -w "%{http_code} $path\n" "$SITE$path"
   done
   curl -s -o /dev/null -w "%{http_code} unknown path\n" "$SITE/no-such-page/"
   ```

2. **READ-ONLY** — The content is in the HTML, not only in JavaScript. The page source shows the main heading of the page:

   ```bash
   curl -s "$SITE/" | grep -i '<h1'
   ```

3. **READ-ONLY** — Record the headers that the site sends. The template sets no security headers yet (backlog ST-1). Write what you see under **Decisions to check** in `HANDOFF.md`.

   ```bash
   curl -s -D - -o /dev/null "$SITE/" \
     | grep -i -E '^(cache-control|content-security-policy|strict-transport-security|referrer-policy):'
   ```

4. **READ-ONLY** — Open each page in a private browser window. The styles and the interactive parts must load, and the browser console must show no errors. Before you accept cookies, the network tab must show no call to a service that waits for consent (**Outside services** in `HANDOFF.md`).
