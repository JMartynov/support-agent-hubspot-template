# Troubleshooting

Look for the text that you see. Messages of `kit.py` begin with `kit:`. Error codes in capital letters come from the server:
[list of the core](https://github.com/JMartynov/support-agent-core/blob/main/docs/errors.md). Errors of the connection to HubSpot:
[list of the connector](https://github.com/JMartynov/saf-adapter-hs/blob/main/docs/errors.md).

## Install

| You see | Why | What to do | It works when |
| --- | --- | --- | --- |
| `git is not installed`, `uv is not installed` | The program is missing, or the terminal was open before you installed it | [Install it](installation.md#what-you-need) and open a new terminal | `git --version` and `uv --version` show a number |
| `this command failed: git clone ...` | No internet, no access, or a wrong `--source` | Read the message of git above it. Open the address in your browser | `install` shows the name and version of each project |
| `this command failed: git checkout ...` | You changed a file in `projects/`, or the commit in `kit.toml` does not exist | Delete the folder of this project in `projects/` and repeat `install`. Save your changes before | The same |
| `this command failed: uv sync --locked` | Packages could not be downloaded | Read the message of uv above it. Check internet and proxy | The last line is `Installed.` |
| `the projects are missing: run 'uv run kit.py install' first` | `install` did not run or did not end | Run it | `demo` shows the tickets |

## Demo and check

| You see | Why | What to do | It works when |
| --- | --- | --- | --- |
| `demo` shows the old tickets after a change | Without `--reset` nothing is read again | Close Claude, then `uv run kit.py demo --reset` | The new subject is in the list |
| `close Claude first, it holds the demo` | A program has the files open. Seen on Windows | Close Claude, then repeat | The tickets are shown |
| `tickets.jsonl, line 13: each line must be one complete JSON object` | A ticket stands on several lines, or a comma, bracket or quotation mark is missing | Put the ticket on one line | `demo` shows it |
| `FAIL  <ticket>: goes to a person, because of <topic>` | The rule did not stop it, or for another reason | Compare the words of the ticket with `topic_keywords` of this topic | The line says `ok` |
| `FAIL  <ticket>: a draft may be written` and `stopped by: ...` | A rule stops a ticket that you did not expect | Is the rule right? Add the ticket under `[stopped]`. Else make the search pattern narrower | The line says `ok` |
| `FAIL  every topic of the rules ...` and `not in the list: ...` | A topic is misspelled. It would stop nothing | Use the same name in `topics`, `stop_topics_high` and `topic_keywords` | The line says `ok` |
| `FAIL  every name under [stopped] ...` and `no such ticket: ...` | A name in `expected.toml` is misspelled | Use the `case_id` of the ticket | The line says `ok` |
| `FAIL  "..." finds "..."` | Another article comes first, or none | Use the words of customers in the title or text of the article. Check `status` and `effective_to` | The line says `ok` |
| A long Python message that ends with `the server stopped, its log is ...check.saf.log` | The configuration has a mistake | Open the log. Its last line names the mistake, see below | `check` shows its lines |

The last line of the log, for example:

| In the log | What to do |
| --- | --- |
| `unknown key 'stop_topic_high': did you mean 'stop_topics_high'?` | Correct the name in `policy.yaml` |
| `topic_keywords.export[0] is not a valid regular expression` | Correct the search pattern. `[0]` is the first one of the topic |

## Claude

| You see | Why | What to do |
| --- | --- | --- |
| `claude` is not found | Claude Code is not installed, or the terminal is older | [Install it](installation.md#what-you-need) and open a new terminal |
| `unknown option '--restricted'` or similar | Claude Code is too old | Update it. Do not leave the option out when you work with your own HubSpot |
| Claude does not know the tools | It was started without the option `--mcp-config`, or `connect` was not repeated after you moved the folder | Run `connect` again and copy the whole line |
| Claude has no draft and says that a person must decide | A rule stopped the ticket. This is right for a sensitive topic | `check` shows which rule. Change `policy.yaml` only if the rule is wrong |
| `BLOCKED` for every draft | The switch is off | Look at `ai_enabled` in `config/kill_switch.yaml`, and at the variable `SAF_AI_ENABLED` |
| A new rule in `demo.saf.yaml` has no effect | Claude works with the copy in `.state` | Run `connect demo` again and start Claude again |

## Your own HubSpot

| You see | Why | What to do | It works when |
| --- | --- | --- | --- |
| `live.saf.yaml is missing: copy live.saf.yaml.example and fill it in` | The file does not exist yet | Copy it, without `.example`, and fill it in | The next message, or the ticket |
| `... still has a placeholder: <...>` | A marked place was not filled in | Replace the text with the brackets | The same |
| `the variable HUBSPOT_TEST_TOKEN is not set in this window` | A variable counts only in the terminal where you set it | [Set it again](quick-start.md#connect-a-test-account-of-hubspot) in this terminal | `read` shows the ticket |
| `TICKET_NOT_IN_TEST_ALLOWLIST` | This id is not in `test_ticket_allowlist` | Add the **id**, in quotes. Only test tickets | `read` shows the ticket |
| `test_account.yaml is missing ...` | The same for the file with your accounts | Copy `test_account.yaml.example` and fill it in | The next message, or the ticket |
| `hubspot refused the request (401)` or `(403)` | The key is wrong, or lacks a right | Compare it with the [list of rights](https://github.com/JMartynov/saf-adapter-hs/blob/main/docs/configuration.md#keys-and-their-rights) | `read` shows the ticket |
| `writing to this portal is not allowed` | The account of the key is not on your list of test accounts, or one of the two lists is empty | Fill in both lists of `test_account.yaml`. Never put a real account on the list of test accounts | The note is in the ticket |
| The server says that a note exists, but the ticket has none | The server remembers a note of an earlier test account with the same id | Delete the folder `.state/live` | The note is written |

## Report a problem

Open an [issue](https://github.com/JMartynov/support-agent-hubspot-template/issues) with the command, the message and your
versions. Never send a key, a name of a customer or the text of a real ticket.
A security problem goes the way in [SECURITY.md](../SECURITY.md).
