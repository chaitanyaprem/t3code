# Welcome page

M3 Code shows a Welcome page when you open a new installation. Existing
workspaces skip it. It shows what M3 Code found on the computer you are using,
on one page: your agents, projects from your Claude Code, Codex, OpenCode, and Pi history,
and the phone app. Only an agent is needed to start chatting.

To see the page again, go to **Settings → About → Welcome page** and select
**Open**. Direct links, such as Settings, open normally before setup is done.

The hosted app at app.t3.codes does not open the page. With no computer connected,
it asks you to sign in to T3 Connect, then to install M3 Code and run
`t3 connect` on your computer. From home, it adds compatible computers linked to your account and
opens the app. To add more computers later, use **Settings → Environments**.

If M3 Code cannot confirm the workspace during startup, it shows
**Still connecting** instead of opening the app. Select **Reload** to try again.

If M3 Code cannot read your saved settings, it shows **Could not read settings**.
Select **Retry** after storage becomes available. Setup does not replace
unreadable settings with defaults.

## Agents

M3 Code lists detected agents first (ready ones on top), followed by **Add more agents** for all other supported providers:

- **Turn on**: Enables a disabled provider and checks its install and sign-in status.
- **Claude Code**: **Install** or **Sign in** opens a setup terminal using the vendor's installer (so **Update now** keeps working in Settings).
- **Codex**: **Set up** offers ChatGPT sign-in or your existing Codex CLI.
- **Outdated or other agents**: **Update** or selecting the agent opens its page in **Settings → Providers**. **Browse** opens the ACP Registry.
- **Desktop CLI**: Click **Add to PATH** if the `t3` command isn't yet on your shell `PATH`.

Click **Start** once at least one agent is ready, or **Start without an agent** to enter the app immediately (checked projects still import).

## Phone

Select **Set up** and scan the code with your phone. It opens the App Store on an
iPhone and Google Play on Android. Then select **Sign in to T3 Connect** and allow
this computer when M3 Code asks, so the app can reach it. Sign in to the app with
the same account. If you are signed in but this computer is not shared yet, select
**Set up T3 Connect**. If T3 Connect is on but the app cannot reach this computer,
select **Check T3 Connect** to see why. The page leaves the phone out on builds
without T3 Connect, or when your organization turns it off. You can still pair the
app with a code from **Settings → Sharing & access**.

## Projects

M3 Code finds directories that Claude Code, Codex, OpenCode or Pi has used. Git repositories
are listed first, newest activity on top. When the remote is on GitHub, the
group shows the repository as `owner/name`. Clones with the same remote share
one group. Directories that are not git repositories sit under "Other folders".

## Projects and conversation import

M3 Code scans directories used by Claude Code, Codex, and Pi (turn on Pi under **Add more agents** to include Pi sessions).

Imported projects include Claude, Codex, OpenCode and Pi conversations active within the last
30 days. You can continue those conversations in M3 Code. Pi is off by default:
open **Add more agents** and select **Turn on** next to Pi, and the page looks for
its sessions too. Pi sessions
are read from each enabled Pi provider's session directory, which follows
`PI_CODING_AGENT_SESSION_DIR` and `PI_CODING_AGENT_DIR` in its environment. A
Pi conversation imports its active branch, the one Pi reopens. OpenCode
conversations are read from the database of each enabled OpenCode provider.
M3 Code asks the configured OpenCode executable for its database with
`debug paths db`, using that provider's environment. This selects the same
file the provider uses, including a custom `OPENCODE_DB` or channel build.
The lookup can create OpenCode's `log` and `repos` directories and write `opencode.log`.
If the command cannot report a local file, M3 Code logs a warning and reads the
database that `OPENCODE_DB` names in that provider's environment, when that file
exists. Otherwise the provider's history is skipped. The default file is not
guessed, because a channel build keeps its conversations in a different one.
Only conversations that OpenCode 2 stored are read. An OpenCode
provider set to use an external server (**Server URL**) is not searched,
because its conversations live on that server. A session archived in OpenCode
after the page listed it is left out. A session forked from another is imported
as its own conversation, with the messages it copied, as OpenCode lists it.

Conversation import is best effort. M3 Code keeps the first user prompt and the
newest remaining visible user and assistant messages, with 200 messages total.
It omits tool activity and attachments. For Codex, it omits generated setup
context only when a canonical user event and a valid shared turn ID identify the
same user turn. Ambiguous legacy or response-only context stays in the imported
conversation so M3 Code does not remove user text. For Claude, slash commands
and `!` shell commands appear as you typed them; their output, background task
notifications and interruption markers are left out, and a conversation that
only ran commands such as `/clear`, with no reply, is skipped. It reads one
conversation at a time and skips files larger than 4 GiB. It also skips a conversation when the
message text and metadata it keeps need more than 32 MiB of memory. Tool output
does not count toward that limit. It skips a conversation with more than 100,000
records every time, so opening the page again does not import it. It ignores
malformed records and conversations with no messages, such as a session opened
in an editor but never used. It skips unreadable or unparseable conversations.

Conversation import is best-effort:

- Keeps the first user prompt and the most recent visible user/assistant messages (up to 200 messages total), omitting tool activity and attachments.
- Skips malformed/empty sessions, files over 4 GiB, sessions over 32 MiB of kept text/metadata, or sessions with over 100,000 records.
- Each import pass reads up to 100 conversations and 4 GiB per project. Reopen the Welcome page and select the project in **Review all** to continue importing a larger batch; already-imported conversations are skipped.
