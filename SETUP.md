# Setting up SimAgentation

> [!TIP]
> This page is written for an AI coding agent. Paste this into Claude Code, Codex, Cursor or any other agent, and it does the rest:
>
> ```
> Set up SimAgentation for me by following https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/SETUP.md
> ```

You're setting up SimAgentation for the user. It streams their iOS simulator to the browser, where they click elements or draw boxes and write what should change; each note reaches you through an MCP server, with screenshots and strings to search the source for. Work through the steps in order.

Before you run anything that installs software or changes the user's agent configuration, say what you're about to run and wait for their go-ahead.

## Read these first

Once it's set up, you're the one the user's notes go to, so read how SimAgentation works before installing it. Fetch these the way you fetched this page:

- [README.md](https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/README.md): what SimAgentation does, the ways to install it, and how the user annotates.
- [skills/sim-agentation/SKILL.md](https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/skills/sim-agentation/SKILL.md): how you'll work through the user's annotations, from reading one and finding its code to resolving it.
- [skills/sim-agentation-sdk/SKILL.md](https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/skills/sim-agentation-sdk/SKILL.md): adding the SimAgentationPlus SDK to an app, for step 4.

## 1. Check the Mac

Run these and read the results:

```sh
uname -m                                    # arm64: Apple Silicon
xcodebuild -version                         # Xcode 26 or later
xcrun simctl list devices available | head  # at least one iOS simulator
```

- An Intel Mac (`x86_64`) isn't supported. Stop and tell the user.
- On Linux (`uname -s` says `Linux`) there's no release to download: follow [Linux in the README](https://github.com/derek-eliza/sim-agentation/blob/main/README.md#linux) to build it from source, then register `app/host/.build/debug/sim-agentation mcp` as the MCP server (see "Any other agent" below) and continue at step 3.
- Without Xcode 26 or later, the user installs it from the App Store or developer.apple.com, then opens it once to finish installing its components. You can't do this for them. iPhone Duo needs Xcode 27.1.
- With no simulators listed, Xcode's iOS platform is missing: the user adds it in Xcode, under Settings > Components.

## 2. Install it for the agent you're running in

Use the section for your own agent. The plugin brings the MCP server, two skills (one for working through annotations, one for adding the SDK to an app), and SimAgentation itself: the first time the server starts, it downloads the matching release (about 2 MB) into `~/Library/Caches/sim-agentation`.

### Claude Code

```sh
claude plugin marketplace add derek-eliza/sim-agentation
claude plugin install sim-agentation@sim-agentation
```

The plugin's tools load with the next session: ask the user to start a new one.

### Codex

```sh
codex plugin marketplace add https://github.com/derek-eliza/sim-agentation.git
codex plugin add sim-agentation@sim-agentation
```

The plugin's tools load with the next session: ask the user to start a new one.

### Cursor

Cursor adds plugins from its own interface: point the user to [Cursor's guide](https://cursor.com/docs/plugins#installing-plugins) with this repository, `https://github.com/derek-eliza/sim-agentation`. If they'd rather you set it up, install the skills yourself:

```sh
npx skills add derek-eliza/sim-agentation -a cursor -y
```

Then add the `sim-agentation` server from [.cursor-plugin/mcp.json](https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/.cursor-plugin/mcp.json) to `~/.cursor/mcp.json`, merging it into what's there rather than replacing the file. It downloads this repository's release the first time it starts.

### Any other agent

```sh
npx skills add derek-eliza/sim-agentation -a <agent> -y
```

`-a` names the agent to install the skills for, as the [skills CLI](https://github.com/vercel-labs/skills#supported-agents) spells it, and `-y` skips its questions, which you can't answer from a script. Then add a stdio MCP server to your client's configuration, named `sim-agentation`, with the command and arguments from [.cursor-plugin/mcp.json](https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/.cursor-plugin/mcp.json).

Don't install it with Homebrew: that formula is upstream's release, which lacks this fork's security fixes.

## 3. Check that it works

- In the new session: the `sim_*` tools are there, and `sim_get_pending` answers "No pending annotations."
- The MCP server starts the page on http://localhost:38470 when it isn't running. The user opens it, signs in (step 5), picks a simulator on the left and presses **Start** if it isn't running.

If a step fails, [skills/sim-agentation/references/setup.md](https://github.com/derek-eliza/sim-agentation/raw/refs/heads/main/skills/sim-agentation/references/setup.md) lists what each error means.

## 4. Optional: exact source locations

If the user builds their own iOS app and it's in your workspace, annotations can carry the Swift file and line of each tagged view. The `sim-agentation-sdk` skill, which you read above, adds the SimAgentationPlus SDK to their project. It edits the project, so offer it and let the user decide.

## 5. Tell the user how to use it

Keep it to a few lines:

1. Open http://localhost:38470. To sign in, run the command your agent gives you (the MCP server's instructions name it), approve it with Touch ID or your Mac's password, and enter the username `sim-agentation` with the password it shows. Then pick a simulator.
2. Press ⇧⌘D for Design Mode. Click an element or drag a box, write what should change, and press ⌘↩.
3. Ask you to "go through my simulator annotations", or to "watch for my annotations" and fix them as they arrive.

For everything else, point them to the [README](https://github.com/derek-eliza/sim-agentation#readme).
