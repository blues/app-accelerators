# Blues Application Accelerators

Fully documented proof-of-concept reference applications for assembling Notecard- and Notehub-powered solutions.

[Click here](https://dev.blues.io/example-apps/accelerators/) to browse all the accelerators.

> [!IMPORTANT]
> These reference applications are intended to provide inspiration and help you get started quickly. They use specific hardware choices that may not match your own implementation. Focus on the sections most relevant to your use case. If you'd like to discuss your project and whether it's a good fit for Blues, [feel free to reach out](https://blues.com/contact-sales/).

## What is an Accelerator?

At Blues we are making wireless IoT easier for developers and more affordable for all. This collection of app accelerators is intended to help you get new Notecard- and Notehub-powered projects up and running quickly.

Each accelerator:

* 📚 **Provides a complete walkthrough.**
  * By following the writeups you can recreate each accelerator in its entirety.
* ⚙️ **Includes a full list of the hardware you need.**
  * We link to specific sensors and boards so you know exactly what to get.
* 👨‍💻👩‍💻 **Uses open-source firmware.**
  * We provide the firmware as well as instructions for running it on your devices.
* 📱 **Provides a way of viewing your device data.**
  * We show you how to get the data to a useful place to view, which sometimes is a web dashboard, and sometimes is SMS alerts.
* 📘 **Is free to copy, fork, and build upon.**
  * This repository uses the Apache 2.0 license, which means each accelerator is free for personal and commercial use.

## Using with AI coding agents

[AGENTS.md](AGENTS.md) tells AI coding agents what the accelerators are, how
they are structured, how to build and adapt one, and mistakes to avoid. Agents
read it automatically when they work inside a clone of this repository.

If you copy one accelerator into your own project, copy AGENTS.md with it and
add this line to your project's `AGENTS.md`, pointing at wherever you saved the
copy:

    Before writing code that uses Notecard, follow @path/to/AGENTS.md

Put a backslash before each space in the path: an unescaped space ends the
path, and Claude Code skips a path it can't find without saying so.

Claude Code loads the file when the session starts. Codex, Cursor and GitHub
Copilot see the line as an instruction to read the file. If your project also
has a `CLAUDE.md`, Claude Code reads it instead of `AGENTS.md`, so make sure it
contains the line `@AGENTS.md`.

For Notecard API docs and request validation, also connect the
[Blues Expert MCP](https://dev.blues.io/tools-and-sdks/generative-ai-tools/blues-expert-mcp/).
