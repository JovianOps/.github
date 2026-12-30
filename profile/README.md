<img src="./logo.png" alt="JovianOps logo: a figure in a black suit with a stone letter J for a head, holding the Earth between its hands" width="160">

# JovianOps

We make game lighting, small programming languages, command-line tools and PHP packages. Most of it is written in Rust, Python or PHP.

## Fumen

[Fumen](https://github.com/JovianOps/Fumen) adds real-time bounce light and reflections to Unity, Unreal Engine and Godot, with no lightmap baking.

[![The same wooden hall rendered by Fumen, by Unreal's Lumen and by a path tracer, from four camera positions](https://raw.githubusercontent.com/JovianOps/Fumen/HEAD/demo/valhalla.jpg)](https://github.com/JovianOps/Fumen#benchmark-scenes)

The right column is the path-traced reference. In both of our test scenes on a GTX 1650, Fumen Fast landed closer to it than Lumen High (Unreal's own lighting) in about the same GPU time.

## Other projects

**Languages and editors**

- [kaelo](https://github.com/JovianOps/kaelo): a scripting language to embed in a game or tool. It has no null and no garbage collector. Rust.
- [vela](https://github.com/JovianOps/vela): the text half of a code editor (buffer, cursor, find and replace, highlighting) with no dependencies. Rust.

**Command line**

- [deadcode](https://github.com/JovianOps/deadcode): lists functions, classes and types that nothing else in a repo mentions. Rust.
- [sysdoctor](https://github.com/JovianOps/sysdoctor): checks disk space, network and `PATH`, and finds your largest files. Python.
- [miniserve-lite](https://github.com/JovianOps/miniserve-lite): serves a folder over HTTP. Python.
- [cheat](https://github.com/JovianOps/cheat): prints your own notes, so `cheat git` shows `~/.cheat/git`. Shell.
- [SmartShell](https://github.com/JovianOps/SmartShell): system info, weather and Snake inside PowerShell 7.6.6 or newer.

**For coding agents**

- [cortex](https://github.com/JovianOps/cortex): 36 skills for Claude, Codex, Gemini, Cursor and Copilot, each with a Python script that checks the result.
- [your-result-critic](https://github.com/JovianOps/your-result-critic): a Claude Code plugin that has a second agent score the work and send it back. Unfinished, and it can use up your usage limit.

**PHP and Drupal**

- [bdd-steps](https://github.com/JovianOps/bdd-steps): Behat steps for testing HTTP, JSON, XML and HTML. No browser steps yet.
- [beacon](https://github.com/JovianOps/beacon): tells your PHP app which host and environment it is running in.
- [jetstream](https://github.com/JovianOps/jetstream): a Drupal 11 project template.
- [draft](https://github.com/JovianOps/draft): a starter for Drupal modules and themes.

**For fun**

- [larper](https://github.com/JovianOps/larper): turns a random Wikipedia article into a role to play. [Download it](https://github.com/JovianOps/larper/releases/latest) for Windows, Linux or macOS.

[See all repositories](https://github.com/orgs/JovianOps/repositories)

## Using the code

Licenses differ, so check the repo before you reuse anything. Fumen, kaelo, vela, sysdoctor, SmartShell and cortex are MIT. larper and your-result-critic are Apache 2.0. bdd-steps, beacon, jetstream and draft use our own source-available license, which only covers internal development and testing. deadcode, miniserve-lite and cheat have no license file yet.

Found a bug? Open an issue in that project's repo.
