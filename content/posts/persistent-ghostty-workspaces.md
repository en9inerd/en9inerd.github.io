+++
title = "Persistent Ghostty workspaces on top of zmx"
date = 2026-12-12T19:34:00-05:00

[taxonomies]
tags = ["terminal", "productivity", "macos", "tmux"]
+++

<a href="https://github.com/en9inerd/gws">\[ gws \]</a>

I've been waiting for [Ghostty] to introduce persistent sessions attached to individual panes and tabs, but right now I doubt that will happen anytime soon. There have been several discussions about this with Mitchell and other users and developers. I initially thought [zmx-scripts] would be a good enough temporary solution until the developers added native support.

However, things have changed since Mitchell started [Superlogical] and began working on Rex, a terminal multiplexer designed to bring together local and remote development, coding agents, background jobs, and other kinds of work. Rex keeps sessions running on a server, so you can reconnect to them from different clients and devices. It seems that Mitchell is now exploring persistent sessions through a broader solution that goes beyond Ghostty itself.

In the near future, development will continue to focus on improving [libghostty]. I just hope they'll add some way for tools to control Ghostty on Linux, similar to what AppleScript provides on macOS, so we can create and manage panes and tabs there too.
<!--more-->

Given all this, if I want persistent sessions, I can use Rex, but it has a lot of features I don't need. I rarely do remote development, especially with LLMs. Besides, Neovim 0.13 now includes native Remote-SSH support, so I don't really need all of Rex's features. Another option is [gmx], but it's not quite what I'm looking for either. It uses [zmx] and AppleScript to manage Ghostty sessions, panes, and tabs. It also supports remote hosts. What I want is something simpler and more focused on project workspaces: I define a project's layout once, and a command creates it in Ghostty. If I close the terminal, I can run the command again later to restore the workspace, including any missing panes.

That's why I ended up building [gws], my own lightweight wrapper around zmx, using AppleScript to control Ghostty since it supports it on macOS.

For the session picker, I decided to integrate [fzf]. This lets me select configured projects (which essentially act as workspaces) and add new sessions to panes or tabs using keyboard shortcuts. It also gives me a way to restore the entire workspace if I accidentally close the terminal or something similar happens.

Essentially, I ended up with something similar to the [zmx-scripts] setup I'd been using, but with sessions mapped to actual Ghostty panes and tabs through AppleScript, with their layouts organized into project workspaces.

And that's how gws came about. I won't hide the fact that I used LLMs during development, especially for testing. I implemented it in [Odin], simply because it's a systems programming language that I happen to enjoy working with.

The [README] covers what gws does, its requirements, installation, configuration, and available commands. [WORKFLOW.md] is more of a practical walkthrough, showing how to set up a project, open its workspace, add panes and tabs, switch between sessions, and restore everything later.

[Ghostty]: https://ghostty.org/
[Superlogical]: https://www.superlogical.com/
[libghostty]: https://github.com/ghostty-org/ghostty
[zmx]: https://github.com/neurosnap/zmx
[fzf]: https://github.com/junegunn/fzf
[Odin]: https://odin-lang.org/
[zmx-scripts]: https://github.com/en9inerd/zmx-scripts
[gmx]: https://github.com/nicosuave/gmx
[gws]: https://github.com/en9inerd/gws
[README]: https://github.com/en9inerd/gws/blob/master/README.md
[WORKFLOW.md]: https://github.com/en9inerd/gws/blob/master/WORKFLOW.md
