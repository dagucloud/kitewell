<p align="center">
  <strong>English</strong> · <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://kitewell.com/#film">
    <img src=".github/readme/hero-en.webp" width="100%"
      alt="A script written by hand stops when a supplier portal's sign-in page changes. Kitewell's next run finds the new Sign in button, keeps it, and the run after that replays it.">
  </a>
</p>

<h1 align="center">A thousand entries a day,<br>fast and cheap with AI.</h1>

<p align="center">
  Describe a chore, and AI works your browser and desktop apps the way a
  person would, then saves the steps as a workflow. The learned steps repeat
  without AI working out every click, so a thousand entries stay fast and
  cheap. Every run is recorded, a failure sends you an alert, and important
  steps wait for your approval. Runs start on a schedule or a webhook, and you
  can follow them from your phone.
</p>

<p align="center">
  <a href="https://kitewell.com/#film"><strong>▶ Watch the 62-second film</strong></a> ·
  <a href="https://kitewell.com/download/">Download</a> ·
  <a href="https://kitewell.com/docs/getting-started/">Get started</a> ·
  <a href="https://kitewell.com/docs/">Docs</a> ·
  <a href="https://kitewell.com/examples/">Examples</a> ·
  <a href="https://kitewell.com/pricing/">Pricing</a>
</p>

<p align="center">
  <sub>On macOS 13+ and Windows 10+, or in your browser with <a href="https://app.kitewell.com/">Kitewell Cloud</a>. Free for 14 days, no card needed.</sub>
</p>

---

## See it work

Real recordings of Kitewell's chat window, unedited and sped up evenly: one
request in plain words, then everything the AI and the app did.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://kitewell.com/"><img src="website/public/videos/proof/websites-en.webp" alt="Kitewell's chat proposes a weekday workflow that collects a supplier portal's new invoices into Excel. Real recording, 3x speed."></a>
      <p><strong>Websites.</strong> Asked to add a supplier portal's new
      invoices to an Excel file every weekday, the AI signs in to a stand-in
      portal in a browser shown in the chat, while you type the password into
      a card. It tries its draft and proposes the workflow. The run waits with
      the invoices it found until you say go.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://kitewell.com/coding-agents/"><img src="website/public/videos/proof/agents-en.webp" alt="Kitewell's chat proposes a nightly workflow where Claude Code fixes failing tests and Codex reviews the change. Real recording, 2x speed."></a>
      <p><strong>Coding agents.</strong> Asked to have Claude Code fix a demo
      repository's failing tests every night and Codex review the change, the
      assistant proposes the scheduled workflow and runs it. The run waits
      with both summaries until you say go, then commits the fix to a new
      local branch.</p>
    </td>
  </tr>
</table>

## How it works

1. **AI builds it.** Describe the job in plain words. The assistant lays out
   every step for you to check, works the site in a browser you can watch, and
   tries the draft without sending anything out. Nothing runs until you apply
   it.
2. **Your computer runs it.** On a schedule, from a webhook, or from your
   phone. It stops for your OK wherever you put a gate.
3. **AI maintains it.** When a site or app changes, AI finds the new way,
   keeps it, and the run shows what it fixed. When a run fails, AI tells you
   why.

## Browser automation, built by AI and maintained by AI

Tell Kitewell the job in plain words. AI signs in, clicks, types, and collects
in a browser you can watch and take over, and writes the steps from what
worked. Later runs repeat them, and when the site changes, AI finds the new
way and keeps it.

| Step | What the browser did | Result |
| --- | --- | --- |
| Open page | `127.0.0.1:4320/billing/invoices` | Completed |
| Do | Type ops@example.com into the email field | Replayed |
| Do | Type `%password%` into the password field | Replayed |
| Do | Click Sign in | **Recovered** |
| Make sure | text "Invoices" | Completed |
| Collect | Every invoice issued since the last weekday | Completed |

<sub>From a real run against a stand-in supplier portal, as Kitewell shows it.
The portal had moved its sign-in button, so AI found the new one and kept it;
the next run replayed it.</sub>

- **Behind any sign-in.** Sign-ins stay in Kitewell's own browser profile on
  the computer. Sites that ask for a client certificate work too.
- **Passwords stay out of the model.** A password is named in the step and
  typed from the computer's secrets; the model sees only the name.
- **It shows what it fixed.** Each run marks the steps it repeated and the
  ones AI fixed, with screenshots.

<details>
<summary><strong>The workflow behind it, in plain YAML</strong>: a supplier
portal, a desktop accounting app, an approval, and an email</summary>

```yaml
type: graph
schedule: "0 9 * * 1-5"
secrets:
  - name: PORTAL_PASSWORD
    ref: harbor-supply/password
llm:
  model: kitewell-agent-computer
steps:
  - id: collect
    name: Collect new invoices
    action: browser.run
    with:
      url: https://portal.harborsupply.example/billing/invoices
      variables:
        password: ${env.PORTAL_PASSWORD}
      do:
        - act: If a sign-in form is shown, type ops@example.com into the email field and %password% into the password field, then sign in
        - expect: The invoice list is shown
        - extract:
            instruction: Every invoice issued since the last weekday, with its number, date, item, and amount
            schema:
              type: object
              properties:
                invoices:
                  type: array
                  items:
                    type: object
                    properties:
                      number: {type: string}
                      date: {type: string}
                      item: {type: string}
                      amount: {type: string}
      browser:
        profile: harbor-supply
  - id: enter
    name: Enter them in Ledger
    depends: [collect]
    action: computer.run
    with:
      variables:
        invoices: ${steps.collect.outputs.invoices}
      do:
        - launch: {command: open, args: [-a, Ledger]}
        - act: For each invoice in %invoices%, add a new bill from Harbor Supply Co. with its number, date, and amount, but do not save
        - expect: The new bills are listed with their amounts
        - screenshot: before-save
    approval:
      prompt: Save these bills in Ledger? Check the before-save screenshot.
  - id: save
    name: Save them in Ledger
    depends: [enter]
    action: computer.run
    with:
      do:
        - act: Save the new bills
        - expect: The bill list shows the new bills as saved
  - id: summary
    name: Email me a summary
    depends: [save]
    action: mail.send
    with:
      mailbox: me@example.com
      to: me@example.com
      subject: Invoices entered in Ledger
      message: |
        Entered in Ledger today:
        ${steps.collect.outputs.invoices}
```

[See this example in full →](https://kitewell.com/examples/supplier-invoices/)

</details>

[How website automation works →](https://kitewell.com/docs/browser/)

## Coding agents: Claude Code, Codex, and 13 more, on your schedule

Put the coding agents you already use to work while you're away, on the
sign-in you already have.

**Claude Code · Codex · Cursor · Gemini · GitHub Copilot · Aider · Amp · Cline
· DeepSeek · Droid · Goose · Kiro · OpenCode · Pi · Qwen**, and any other CLI
as a custom command.

- **Chain them.** One writes, another reviews. Run them side by side, or once
  per repository from a sheet.
- **Keep going at the limit.** When an agent hits its usage limit or fails,
  the next one you listed takes over.
- **Nothing ships unchecked.** A gate holds the push until you approve. Send
  it back, and the agent runs again with your notes.
- **Started by GitHub.** An issue or pull request can start the run through a
  webhook, with no open ports.

<details>
<summary><strong>Fix failing tests overnight</strong>: Claude Code fixes,
Codex takes over if it can't, and nothing is pushed until you approve</summary>

```yaml
type: graph
schedule: "0 2 * * 1-5"
# Replace this with a clone of your repository that nobody works in, and
# make test with the command that runs your tests.
working_dir: /absolute/path/to/repo
steps:
  - id: test
    name: Run the tests
    run: |
      git switch main >&2
      git pull --ff-only >&2
      if make test >&2; then echo passed; else echo failed; fi
    output:
      result: {from: stdout}
  - id: fix
    name: Fix what failed
    depends: [test]
    preconditions:
      - condition: ${steps.test.outputs.result}
        expected: failed
    action: harness.run
    with:
      provider: kitewell-agent-claude
      fallback:
        - provider: kitewell-agent-codex
      prompt: |
        The test suite on main fails. Create or reset a branch named
        fix/nightly-tests from main, run make test, and find the cause. Fix
        the code; change a test only when the test itself is wrong, and say
        so. Run the tests until they pass, then commit. Do not push. End with
        what failed, why, and what you changed.
    output: NOTES
    approval:
      prompt: Push fix/nightly-tests and open a pull request?
  - id: push
    name: Push and open the PR
    depends: [fix]
    run: |
      git push -u origin fix/nightly-tests --force-with-lease
      gh pr create --fill --base main --head fix/nightly-tests
```

[See this example in full →](https://kitewell.com/examples/fix-failing-tests/)

</details>

Each vendor's terms apply. [Coding agents in Kitewell →](https://kitewell.com/docs/ai/)

## Beyond the browser

- **[Desktop apps with no API.](https://kitewell.com/docs/desktop/)** A model
  reads the screen and works the app. Later runs replay on Windows by the
  app's own buttons and fields, and on macOS from the screen.
- **[Excel, row by row.](https://kitewell.com/docs/spreadsheets/)** Runs once
  per row of the workbook you already have and writes each result back beside
  it. Merged headers, era dates, and full-width digits included.
- **[Email.](https://kitewell.com/docs/email/)** Find, read, file, and send
  mail in Microsoft 365, Gmail with an app password, or any IMAP mailbox.
- **[Scripts, servers, and APIs.](https://kitewell.com/docs/workflow-builder/)**
  Commands, Docker, SSH rollouts a few machines at a time, and any OpenAPI,
  with decision steps that choose the next path.

## It starts on its own

- **[Schedules.](https://kitewell.com/docs/scheduling/)** Daily, on weekdays,
  or any schedule, in your time zone. Starts a sleeping computer missed are
  caught up when it wakes.
- **[Webhooks.](https://kitewell.com/docs/webhooks/)** GitHub, Stripe, Slack,
  or any service starts a workflow on your computer through Kitewell's relay.
  Signatures are checked, no port is opened, and a request waits up to 7 days.
- **[From anywhere.](https://kitewell.com/docs/mcp/)** From ChatGPT or Claude
  on your phone, from Claude Code or Codex over MCP, or with a REST call.

## Approve and follow runs from your phone. Know why one failed.

![A finished invoice run in Kitewell, with each step's status and the selected step's output](website/src/assets/docs/en/runs-run-view.png)

- **Approve or send back.** Any step can wait for your OK. Approve it, or send
  it back with a note, from the run, a notification, or ChatGPT and Claude on
  your phone.
- **[Runs in your browser.](https://kitewell.com/docs/console/)** Dagu Console
  shows each run of a synced project and the computer it ran on. Open it on
  your phone. Included in every plan.
- **Alerts.** Slack, Microsoft Teams, PagerDuty, email, or a desktop
  notification when a run fails, waits for you, or misses its schedule. With
  Personal and Team.
- **When a computer goes quiet.** Dagu Console emails you when a computer
  stops reporting for 10 minutes: asleep, offline, or Kitewell quit. Turn it
  on for computers meant to stay on.
- **Failure diagnosis.** AI reads a failed run and says whether to try again,
  step in, or change the workflow.
- **Run record.** Every step's output, screenshots, and decisions. Retry from
  the step that failed.
- **Test first.** Run one step with real inputs before you save, and try a
  draft without sending anything out.
- **Notes that stay.** The assistant keeps what it learns in knowledge pages,
  for you and whoever takes over.

<sub>ChatGPT Plus and Pro can read runs but not approve them.</sub>

## Run it on every computer. Watch them all from one place.

- **[Every computer, one view.](https://kitewell.com/docs/console/)** Dagu
  Console lists each computer's status, Kitewell version, and today's runs.
  One alert per workflow, however many computers run it, closed by the next
  success on any of them.
- **[Sync and roles.](https://kitewell.com/docs/cloud-sync/)** Share projects
  with Viewer, Editor, and Admin roles. Each computer keeps its own sign-ins
  and secret values.
- **[Releases.](https://kitewell.com/docs/releases/)** Promote workflows from
  Dev to Staging to Prod, with a diff and rollback.
- **Robot ledger.** Export a ledger of every workflow for audits, one row
  each.
- **Shared computers (Enterprise).** Computers your organization owns, such
  as a VM in your own Azure or AWS, run workflows day and night with nobody
  signed in. Nothing stops when a laptop sleeps or its owner moves on.
- **Build from a browser (Enterprise).** Sign in with your company account,
  then build and try workflows on the computer they run on while you watch
  its browser. Approve fixes from your phone, with no remote desktop.

## RPA was the right idea. Building it by hand was the problem.

| Hand-built RPA | Kitewell |
| --- | --- |
| A specialist records and scripts every click | AI builds it from your words |
| A changed screen means someone repairs the robot | AI finds the new way and keeps it |
| A robot PC and a license per robot | The computer you have, free to try for 14 days |
| One tool per kind of system | Websites, desktop apps, Excel, and email in one workflow |
| Hard to see what a robot did | Every step, screenshot, and approval in the run record |

[How Kitewell compares →](https://kitewell.com/compare/)

## Your computer, your keys, your files

- **Secret values** are encrypted on the computer, and never synced,
  exported, or backed up.
- **Your choice of AI:** Anthropic, OpenAI, Gemini, OpenRouter, Kitewell's
  included model, or a local model that keeps everything inside your network.
- **No lock-in.** Workflows are plain YAML on the open-source
  [Dagu](https://github.com/dagucloud/dagu) engine. Export a project any time.
- **Quiet in the background.** Runs from the menu bar or tray, with nightly
  backups, edit history, and engine updates that roll back if they fail.
- **What leaves, exactly.** A synced project sends run status and the names of
  failed steps, never logs, output, or secret values.
- **Six languages.** The app speaks English, Japanese, Chinese, Korean,
  French, and German.

[Everything that leaves, and when →](https://kitewell.com/docs/data-flow/)

## Examples

| Everyday work | Coding |
| --- | --- |
| [Supplier invoice downloads](https://kitewell.com/examples/supplier-invoices/), every weekday morning | [Fix failing tests overnight with Claude Code](https://kitewell.com/examples/fix-failing-tests/), every weekday at 2:00 |
| [Website orders from an Excel list](https://kitewell.com/examples/excel-orders/), whenever new orders come in | [Pull request reviews with Codex and Claude Code](https://kitewell.com/examples/review-every-pr/), on every new pull request |
| [Invoice data entry from email](https://kitewell.com/examples/invoice-intake/), every few days | [GitHub issue triage](https://kitewell.com/examples/triage-issues/), on every new issue |
| [A daily email digest](https://kitewell.com/examples/inbox-digest/), every morning | [Dependency updates with Codex](https://kitewell.com/examples/dependency-update/), every Monday |

[All examples →](https://kitewell.com/examples/)

## Pricing

| | Trial | Personal | Team |
| --- | --- | --- | --- |
| Price | $0 for 14 days, no card | $20 a month (¥3,000 in Japan) | $99 a month per computer (¥14,800 in Japan); a year is ten months' price |
| For | Trying Kitewell on your own work | One person's own work at the computer, paid work included | An organization of up to 25 people |
| Computers | Up to 3 | 1 | 1 to 100 |
| People | Up to 25 | 1 | Up to 25, at no extra cost |
| Projects | Up to 15, with 100 workflows each | Up to 5, with 100 workflows each | Up to 15, with 100 workflows each |
| API keys and connected apps | Any number | Any number | Any number |
| Runs with nobody signed in (Windows) | Included | | Included |
| Runs and alerts in Dagu Console | Included | Included | Included |
| Kitewell's alerts, webhooks, MCP Events | Included | Included | Included |
| Shared projects with roles | Included | | Included |
| Included model credits | 100 once | 500 a month | 500 a month per computer |
| Credit packs | | 1,000 for $12 | 1,000 for $12 |

Prices exclude tax. Every plan needs a Dagu Cloud account. Signing in from
Kitewell starts the trial; after it nothing runs until you subscribe, and
projects stay read-only, to open and export. Personal runs while you are
signed in. An organization that runs Kitewell for shared work, on several
people's computers or on a computer set aside for it, needs Team, which you
subscribe to in [Dagu Console](https://console.dagu.sh/kitewell). Credit packs
never expire and are used after the month's credits. For more than 25 people
or 100 computers, shared computers, the workspace in the browser, SSO,
audit-log export, closed-network sync, or an SLA, Enterprise is arranged under
a contract; email [company@descarty.com](mailto:company@descarty.com) for a
quote. Automation agencies resell Kitewell at $69 a computer a month through
the [partner program](https://descarty.com/en/partners/). AI provider usage is
separate.

[Pricing details →](https://kitewell.com/pricing/)

## Install

Kitewell runs on macOS 13 or later, on Apple silicon and Intel, and on Windows
10 version 1809 or later and Windows 11, on x64. Website automation uses
Chrome, or Edge on Windows.

Download the installer from the [download page](https://kitewell.com/download/)
or [GitHub Releases](https://github.com/dagucloud/kitewell/releases), then
follow [Your first workflow](https://kitewell.com/docs/getting-started/).

To use Kitewell with nothing to install, open
[app.kitewell.com](https://app.kitewell.com/) and sign in. Each project made
there runs in [Kitewell Cloud](https://kitewell.com/docs/cloud/), with your
computer closed.

## Documentation

- **Start:** [Install Kitewell](https://kitewell.com/docs/install/) ·
  [Your first workflow](https://kitewell.com/docs/getting-started/) ·
  [Build a workflow](https://kitewell.com/docs/workflow-builder/)
- **Automate:** [A website](https://kitewell.com/docs/browser/) ·
  [A desktop app](https://kitewell.com/docs/desktop/) ·
  [Excel](https://kitewell.com/docs/spreadsheets/) ·
  [Email](https://kitewell.com/docs/email/) ·
  [Import an API](https://kitewell.com/docs/apis/) ·
  [AI agents and models](https://kitewell.com/docs/ai/) ·
  [Run a workflow over a sheet](https://kitewell.com/docs/batches/)
- **Run:** [Schedules](https://kitewell.com/docs/scheduling/) ·
  [Webhooks](https://kitewell.com/docs/webhooks/) ·
  [Runs and logs](https://kitewell.com/docs/runs/) ·
  [Alerts](https://kitewell.com/docs/alerts/) ·
  [Secrets](https://kitewell.com/docs/secrets/) ·
  [Knowledge](https://kitewell.com/docs/knowledge/)
- **Connect and share:** [MCP and API access](https://kitewell.com/docs/mcp/) ·
  [Sync with Dagu Cloud](https://kitewell.com/docs/cloud-sync/) ·
  [Share with your team](https://kitewell.com/docs/sharing/) ·
  [Releases and staged projects](https://kitewell.com/docs/releases/)
- **Operate:** [What leaves your computer](https://kitewell.com/docs/data-flow/) ·
  [Backups](https://kitewell.com/docs/backups/) ·
  [Updates](https://kitewell.com/docs/updates/) ·
  [Troubleshooting](https://kitewell.com/docs/troubleshooting/) ·
  [Uninstall](https://kitewell.com/docs/uninstall/)

## Support

- Questions and bug reports:
  [GitHub issues](https://github.com/dagucloud/kitewell/issues)
- Security vulnerabilities: report privately as described in
  [SECURITY.md](SECURITY.md)
- Release notes: [GitHub Releases](https://github.com/dagucloud/kitewell/releases)
- Team, Enterprise, and business questions:
  [company@descarty.com](mailto:company@descarty.com)

Kitewell is made by [Descarty, Inc.](https://descarty.com/en/)

## About this repository

This repository holds the kitewell.com website, customer documentation,
release notes, and public releases. The application source is not published
here.

### Website development

Requires Node 24 and npm. From this checkout:

```sh
cd website
npm ci
npm run dev
```

Before pushing:

```sh
npm run check
npm test
npm run build
```

The website uses Astro for marketing pages and Starlight for documentation.
Docs are Markdown under `website/src/content/docs/docs/`; the nested `docs`
segment preserves the public `/docs/` route. Published Markdown notes live in
`releases/`. The build checks internal links, including documentation anchors.
The README's animated loops and the repository's social preview card live in
`.github/readme/`. The card renders from `social-preview.html` at 1280×640:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --window-size=1280,640 --force-device-scale-factor=1 \
  --screenshot=.github/readme/social-preview.png \
  "file://$PWD/.github/readme/social-preview.html"
```

Upload it under the repository's Settings → General → Social preview.
