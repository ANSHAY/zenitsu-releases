# Zenitsu plugin for Claude

For people who already use [Zenitsu](https://xernaitech.com/app/zenitsu/), the local task manager and notebook, with Claude on their own computer. It teaches Claude to use Zenitsu well: the rules for tasks, notes, the daily note, repeats and reviews, and two commands. The plugin is text only and adds no tools of its own.

| Part | What it does |
|---|---|
| **`zenitsu` skill** | The rules for tasks, notes, the daily note, repeats and reviews. Claude loads it when Zenitsu is involved, when a to-do comes up, starts or is finished in any project, and when you write a note, a plan or a review, instead of carrying the rules in every project's instructions. It reads your own conventions from the Zenitsu note **Claude › House rules** first. |
| **`/zenitsu:daily-line`** | Adds one line for finished work to today's daily note, under the right bucket and project. If a task already records the work, Claude marks that task done instead. |
| **`/zenitsu:sunday-review`** | Runs the weekly review: reads the week, asks the review questions in one message (unless you already gave the answers), writes the review note, tidies repeats and plans the week. |

## Try it

- "Add a task to Zenitsu: renew the domain, due Friday."
- "I have 45 minutes. What should I work on next?"
- "What did I finish this week in Zenitsu?"
- `/zenitsu:daily-line fixed the login page`

## What Claude does in Zenitsu

The skill and the commands guide Claude in using the Zenitsu tools that your session already has:

- **Reading:** your lists and today's date (`get_overview`), tasks (`list_tasks`, `get_task`, `suggest_next_task`), notes (`search`, `read_note`), finished work (`get_timeline`) and read-only questions (`run_sql_query`).
- **Writing:** tasks (`create_tasks`, `update_tasks`, `update_checklist`, `set_task_repeat`, `skip_occurrences`), notes (`create_note`, `append_to_note`, `update_note`) and the inbox (`capture_to_inbox`, `file_inbox_items`). New buckets, projects, types and statuses (`manage_catalogue`) only after you agree.
- **Deleting:** only after you approve exactly what will be deleted (`delete_tasks`). `restore_tasks` brings deleted tasks back.

While you work, Claude also keeps Zenitsu up to date without a reminder: when a to-do comes up, starts or is finished, it changes the matching task, or adds one line to the daily note, and tells you. If you want changes only when you ask, say so to Claude or write it in your house rules.

## Your own rules

Create a note titled **House rules** in a folder called **Claude** in Zenitsu, and write your conventions there in plain words: special projects, priority bands, which writes need your approval, where reviews go. The skill reads it at the start of every Zenitsu session, and your preferences come before the skill's defaults.

## What is in this plugin

Three skills (two of them are the commands above), this README, a licence, an icon and `plugin.json`. There is no MCP server, no hook and no script, so installing it starts nothing on your computer.

## Privacy

The plugin itself is only text: it runs no program and sends nothing. Zenitsu keeps your tasks and notes on your computer. When Claude reads them through your Zenitsu tools, that content goes to the provider of the AI app you use, like the rest of the conversation. Full policy: [Zenitsu privacy policy](https://xernaitech.com/app/zenitsu/privacy-policy/).

## Help

If Claude says it cannot reach Zenitsu, that session does not have your Zenitsu tools. This plugin does not add them; its rules apply only where Claude already works with Zenitsu. For anything else, [open an issue](https://github.com/ANSHAY/zenitsu-releases/issues) or [contact us](https://xernaitech.com/contact/).
