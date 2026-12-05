# GrokBot skills

Skills and rules for running Grok Bot with Google Drive / Sheets / Gmail bookkeeping workflows.

**Project version:** `1.0.0` (see `config/product.yaml` and `CHANGELOG.md`).

Public repo: https://github.com/agentsdoneright/grokbot-agents-done-right-skills

## License

Operational use (running and customizing these skills for your own
bookkeeping / agent workflows) is allowed under the
[AccessLogic OU Source License](LICENSE). Educational institutes,
educators, and influencers may **not** reuse this material for courses,
training, workshops, or promotions without prior written permission from
AccessLogic OU. Authorized educational/promotional use must name this
project, link [https://agentsdoneright.com](https://agentsdoneright.com),
and state that the material came from this project.

## Start here

> [!NOTE]
> If you feel unsure about running the following bootstrap process, ask your agent the following to verify what will happen (do not run bootstrap yet):

```
Advise me what will happen if you follow the public 
skills repo bootstrap: AGENTS.md from 
https://github.com/agentsdoneright/grokbot-agents-done-right-skills. 
DO NOT RUN the bootstrap. Only advise me what the 
side effects will be.
```

If you are still unsure or uncertain about the effects of this tutorial, the safest approach is to use a **new Google account** (Drive and Sheets for setup; Gmail only later if you run live invoice/email skills — the sample demo does not need Gmail) dedicated to the tutorial, instead of your primary work or personal account. Optionally create a **new GitHub account** as well if you plan to customize skills (Customizable / private copy) so that work stays separate from your main GitHub identity.

## Bootstrap

New to Grok Bot? See the plain-language [Quick start setup](docs/quick-start-setup.mdx) guide (create a Bot, screenshots, recommended defaults).

Paste this into a new Grok Bot chat:

```
Follow the public skills repo bootstrap: read AGENTS.md from 
https://github.com/agentsdoneright/grokbot-agents-done-right-skills, 
then lead me through Quick start setup. Do not invent profile values.
```

What happens next (the agent should explain this in plain language and use **buttons** for choices):

1. It asks your **company name** (and first name if needed).
2. It offers **recommended settings** in one click (Drive folder `/Agents Done Right`, a simple activity log, local scratch folder). You can change something only if you want to.
3. It asks **Yes, set this up** / **Not now** before doing anything lasting.
4. Only after **Yes**: it downloads the skills pack if needed, saves a small settings file, creates a scratch folder, checks Google Drive / Sheets, and creates Accounts and Logs folders on Drive.
5. After verify, it saves a Grok Bot skill called **Agents Done Right** so later chats know to read `AGENTS.md` for bookkeeping (or any request where no skill is obvious). If you already finished Quick start and that skill is missing, ask:

```
Save the Agents Done Right skill from AGENTS.md Quick start
```
6. When setup is done, it lists the **major skills** (Reconcile Bank Statement, Apply spreadsheet updates), links the [full skills list on GitHub](https://github.com/agentsdoneright/grokbot-agents-done-right-skills/tree/main/skills), offers an optional **daily update-check routine**, and notes you can customise skills later with version control (just ask anytime). Then it offers an optional **sample bookkeeping demo** (buttons: show me / skip).

Later if you want to customize a skill, tell the agent — it guides you through a **Customizable** upgrade (private copy + `custom/` overrides; stock skills stay shared). New custom skills, rules, and routines are saved automatically unless you turn that off. 

## Live bookkeeping prompts

After Quick start (including when you skip the sample demo), ask in chat — two main entry points:

**Reconcile** (Import → Categorise → Match → Find Unpaid):

```
Run Reconcile Bank Statement
```

```
Reconcile my bank statement for November
```

**After manual sheet edits** (Apply spreadsheet updates):

```
I have updated the categories
```

```
I have updated the spreadsheet
```

Full skill list (including sub-skills) → [`skills/README.md`](skills/README.md). Standing rules → [`rules/README.md`](rules/README.md).

## Try with test data

After Quick start finishes, the agent **offers to guide** you through a short bookkeeping demonstration. Screenshot walkthrough (Drive folders, spreadsheet tabs including hidden Config / lookup sheets, download and attach sample invoices): [Reconciliation demo](docs/reconciliation-demo.mdx).

You can also paste these prompts yourself **in order** (each stages sample data then runs the matching live skills). Do not use your live inbox CSV for these. Reconcile Bank Statement Test includes Find Unpaid Invoices (and the unpaid sample emails).

```
Run Reconcile Bank Statement Test
```

```
Run Update Bank Statement Test
```

```
Run Reconcile Bank Statement Test for December
```

After the first test, the guided demo walks you through marking **No Invoice Needed** on the sample **Metro Parking** bank line, changing a **Category** on Bank Transactions, then pasting:

```
I have updated the spreadsheet
```

It can also optionally walk you through downloading sample **missing** invoices (Staples, City Rides, Acme in November; Orbit Supplies, Cascade Couriers in December) from `skills/bank-reconciliation/test-data/manual-invoices/` on this repo and dropping them into chat to practice a manual attach. The December paste shows a new month workbook with Categories / Counterparties carried from November.

When the demo finishes (including the December step), the agent **turns off test mode automatically** (deactivates the local session file; leaves practice Config dates on the sample sheets) and suggests deleting the November and December sample Drive folders (with links). Starting live **Reconcile Bank Statement** while test mode is still on also prompts to disable it, unless you clearly asked for a Test/Demo run.

Compare results to `skills/bookkeeping-test/expected-results.md`.

## Clean up the workspace

> [!WARNING]
> This permanently deletes the workspace checkout and all associated skills and rules. You will lose local copies of those files (including any unsaved customizations). Only use it if you intend to remove everything.

To remove the Quick start checkout and associated skills/rules from the Grok Bot workspace, paste:

```
Delete the workspace `/workspace/grokbot-agents-done-right-skills` 
and all associated skills, rules and routines.
```
