+++
title = "Maybe You Don't Need tmux"
date = 2026-07-13T10:21:00-04:00

[taxonomies]
tags = ["terminal", "tmux", "productivity"]
+++

[[ zmx-scripts ]](https://github.com/en9inerd/zmx-scripts)

Until recently, I'd been using tmux for almost two years, and I couldn't imagine my dev workflow without it. But over time I started running into problems with how tmux handled some escape sequences, and I got more and more annoyed by scrolling and rendering issues in various TUI applications. In practice, tmux sits between terminal applications and the terminal emulator, adding an extra rendering layer. On top of that, some Ghostty features simply don't work through tmux, so I can't fully take advantage of what the terminal has to offer.
<!--more-->

I only use tmux for my local dev workflow, and I have no need for remote development. So I started thinking: the only thing tmux was really giving me was persistent sessions, along with their windows and panes. In other words, I needed something that would give me persistent sessions without the extra rendering layer. The first thing that came to mind was [shpool], but the developer wasn't publishing macOS releases, and, as far as I remember, there were also some porting issues. By the time I started looking for a solution, both of those problems had already been fixed in shpool. Still, I found something even more interesting: [zmx], a newer project based on [libghostty-vt], which was already a huge plus for me.

The only thing it was missing was a higher-level abstraction for grouping named sessions into projects, which I implemented with Bash and fzf. It's really just two scripts: one for discovering project directories and creating sessions for them, and another for creating workspaces and managing them. The cherry on top is that both scripts are bound to Ghostty keybindings.

If you are familiar with tmux, the abstraction looks like this: a workspace project ≈ a tmux session, a zmx session ≈ a tmux window, and a Ghostty split ≈ a tmux pane.

After switching, I realized tmux had been solving fewer problems for me than I thought, while introducing some of its own. I no longer have to patch and reload terminfo just to get undercurl working. Using the terminal emulator directly also lets me take full advantage of Kitty Graphics Protocol support without any gymnastics. The scripts for zmx and an explanation of how to use them can be found [here].

[shpool]: https://github.com/shell-pool/shpool
[zmx]: https://github.com/neurosnap/zmx
[libghostty-vt]: https://github.com/ghostty-org/ghostty
[here]: https://github.com/en9inerd/zmx-scripts
