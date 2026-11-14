+++
title = "Telegram message eraser"
date = 2019-03-22T18:09:00-04:00
aliases = ["2019/03/22/telegram-message-eraser"]

[taxonomies]
tags = ["telegram api", "python", "go"]
+++

[[ PyPI Package ]](https://pypi.org/project/tgeraser/) &nbsp;&nbsp;
[[ Python Implementation ]](https://github.com/en9inerd/tgeraser) &nbsp;&nbsp;
[[ Go Implementation ]](https://github.com/en9inerd/go-tgeraser)

If you've been using Telegram for a while, you might have noticed that the official Telegram clients lack a simple way to delete all your own messages from a chat or channel with just one click, especially if you don't have admin privileges. Frustrating, right?

That's where TgEraser comes to the rescue. I've implemented an interactive command-line tool that leverages the power of the Telethon library to solve this problem. It's written in Python and available on PyPI, so you can install it with a simple `pip install tgeraser` command. There's also a Go implementation for those who prefer Go. Short usage instructions are available in the respective GitHub repositories and in the PyPI package description.

Say goodbye to manually deleting messages one by one; with TgEraser, you can regain control over your chat history with just a few simple commands.

Feel free to contribute, suggest improvements, or report any issues on the GitHub repository. Happy messaging! :rocket:
