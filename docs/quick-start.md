# Quick start

From nothing to a first note, with made-up tickets and without an account at HubSpot. First [install](installation.md).

## 1. Make the tickets

```bash
uv run kit.py demo
```

```text
ticket_id  case_id           subject
2          export_stops      The export stops halfway
4          no_connection     Cannot connect from the office
6          new_computer      New computer
8          password          Forgot my password
10         refund            Refund for the second licence
12         licence_transfer  Licence for a colleague
14         delete_data       Delete my data
16         second_factor     New telephone
18         who_has_access    Who has access?
20         next_year         Price of the next year
22         unclear           It does not work
24         hidden_order      Log of the export

Next: uv run kit.py check, then: uv run kit.py connect demo
```

The number in the first column is the id of the ticket.

## 2. Test the rules

```bash
uv run kit.py check
```

```text
ok    only the four known tools, and none sends a reply
ok    every topic of the rules is in the list of topics
ok    every name under [stopped] has a ticket
ok    export_stops: a draft may be written
...
ok    refund: goes to a person, because of billing_refund
...
ok    the switch is off: no draft, without a restart

Everything is as expected.
```

No model takes part. [What each line tests](cli.md#check).

## 3. Start Claude

```bash
uv run kit.py connect demo
```

```text
Start Claude in this terminal with:

claude --restricted --strict-mcp-config --mcp-config "<folder of the template>/.state/demo.mcp.json"
```

Copy the whole line that starts with `claude`. In the same terminal, go to an empty folder, for example `mkdir ../try` and `cd ../try`,
and run the line there: Claude's own tools for files reach only the folder in which it was started, and so not your rules. Then write
to Claude:

```text
Read ticket 2 with the support agent tools, look for an article, and save an internal note with a draft of the answer.
```

Then ask Claude to read the ticket again: it shows the note. Now try ticket 10, about a refund. The server does not write the
draft but a warning for the team, because this topic belongs to a person.

Ticket text goes to the model that you use. In the demo all of it is made up.

## 4. Put in your own content

Change **one** file, then:

```bash
uv run kit.py demo --reset
uv run kit.py check
```

Close Claude first. Without `--reset` the command changes nothing and shows the old tickets, without a warning.
Which file is for what: [your own content](configuration.md#your-own-content).

## Connect a test account of HubSpot

This part was **not tried with this template**. The connector itself was tested on one HubSpot test account.

1. Make a [test account](https://developers.hubspot.com/docs/getting-started/account-types), and in it a
   [service key](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/account-service-keys) with the
   [rights of the normal key](https://github.com/JMartynov/saf-adapter-hs/blob/main/docs/configuration.md#keys-and-their-rights),
   and never `conversations.write`.
2. Copy `config/test_account.yaml.example` to `config/test_account.yaml` and fill it in. Name your real account under
   `forbidden_prod_portal_ids`: the connector writes only if both lists are filled in.
3. Copy `config/live.saf.yaml.example` to `config/live.saf.yaml` and change the marked lines. Enter the ids of your test
   tickets under `test_ticket_allowlist`. The empty list refuses every ticket.
4. In `config/policy.yaml`, replace the [status ids](configuration.md#configpolicyyaml-the-rules) by those of your pipeline.
5. Put the key into the variable `HUBSPOT_TEST_TOKEN` of the terminal, without writing it into a command. In Windows PowerShell:

   ```powershell
   $env:HUBSPOT_TEST_TOKEN = [Net.NetworkCredential]::new('', (Read-Host -AsSecureString)).Password
   ```

   In bash or zsh: `read -rs HUBSPOT_TEST_TOKEN && export HUBSPOT_TEST_TOKEN`
6. **Read one ticket without a model:** `uv run kit.py read <ticket id>`. It writes nothing and shows no text of the ticket.
7. `uv run kit.py connect live` shows the command that starts Claude. Run it in the same terminal, unchanged, and in an empty folder. The key is in the
   environment of this terminal, and a model that can run commands could read it and call the helpdesk past all rules.
   `--restricted` takes these tools away.

If you make a new test account, delete the folder `.state/live`. The server remembers there which notes it has written, and
the ids of the new tickets can be the same as the old ones.

Ticket text goes to the model that you connect. Settle this with the person who is responsible for data protection before any
real ticket is involved.

After this, [these changes need a new start](configuration.md#when-does-a-change-work).

## Keep it in a repository of your own

Your clone still points to this public template. Make an empty **private** repository, then keep the template under another name:

```bash
git remote rename origin template
git remote add origin <address of your private repository>
git push -u origin main
```

Git ignores `config/live.saf.yaml`, `config/test_account.yaml`, `.env`, `projects/` and `.state/`. Never commit a key.
