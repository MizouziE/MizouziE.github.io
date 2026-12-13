---
title: "Enkle Word Game"
url: https://www.mizouzie.dev/projects/enkle-word-game/
date: 2022-04-17
link: https://enkle-word-game.github.io/enkle/
description: "A game built using JavaScript based on the same concepts as Wordle. Designed to be customisable for my young son to enjoy."
tags: ["JavaScript","learning","GitHub"]
related:
  - title: "Code Block Click Copy"
    url: https://www.mizouzie.dev/articles/code-block-click-copy/index.md
  - title: "Blade Trick Randomiser"
    url: https://www.mizouzie.dev/projects/blade-trick-randomiser/index.md
  - title: "Automate Hugo Site Publication to GitHub Pages"
    url: https://www.mizouzie.dev/articles/automate-hugo-site-publication-to-github-pages/index.md
  - title: "Tum | Modo | Postea"
    url: https://www.mizouzie.dev/articles/then-now-after/index.md
  - title: "MySQL Database Migration to a Remote Server from a .gz mysqldump file"
    url: https://www.mizouzie.dev/articles/mysql-database-migration-to-remote-server-from-gz-file/index.md
---

# Enkle Word Game

Try it out: [Enkle Word Game](https://enkle-word-game.github.io/enkle/)

Check out the repo: [enkle-word-game/enkle](https://github.com/enkle-word-game/enkle)

A copy of the popular word puzzle game Wordle made with JavaScript and hosted on a static site.

## The idea

Seeing that my young son was able to stare at his tablet screen for hours if not interrupted, I wanted to make something to at least give him some sort of lesson while he played. All his games are simple, noisy and colourful. I found a nice tutorial on Laracasts that showed how to make a Wordle clone on the popular framework Laravel, but after following along I realised that the whole framework was unnecessary.

## Stripped down

I extracted all the JavaScript working logic from what I had built on the Laravel framework, and applied it to a standalone static site that could be hosted on GitHub pages for free.

## Built up

After getting it working in its primitive form on a static site, and it was stable, I spent a little time developing it further and adding a few features so that my son wouldn't get bored of it too quickly.

### Additions

Beyond the standard 3x5 grid that the laracast tutorial shows you, I added a few buttons and features behind the scenes;

- Add or reduce number of guesses, like a difficulty setting
- Choose the length of the word to guess from 3, 4 or 5 letters

Each addition required a little extra on the JavaScript side of things as well as increasing the size of the library of words that the app uses. It was an interesting challenge.
