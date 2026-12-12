---
title: "💻 terminal.iantiemann.nl: my website as a shell you can ssh out of"
description: "Why I rebuilt this site as an interactive terminal in plain JavaScript: 160+ commands, a fake homelab with a Proxmox cluster to break and restore, 77 achievements, and a test suite that runs every command in three browser engines before anything deploys."
date: 2026-12-12
permalink: /posts/2026/12/TerminalWebsite/
categories: [Projects, 🖥️ Software Development]
tags: [JavaScript 🟨, Web 🌐, Linux 🐧, Playwright 🎭, GitHub Actions ⚙️, Homelab 🏠]
pin: false
published: true
---

# terminal.iantiemann.nl: my website as a shell you can ssh out of

## Introduction

Most of my working day happens in a terminal. SSH sessions into customer servers, `docker compose` on the homelab, `journalctl` when something has gone quiet that should not have. So at some point the question became obvious: why does my own website look like every other portfolio, when the place I am actually at home looks like this?

```
guest@iantiemann:~$ help
```

[terminal.iantiemann.nl](https://terminal.iantiemann.nl) is the answer. It is the same content as this site (about, experience, education, skills, projects and articles), but you get to it the way you would on a Linux box: `cd experience`, `ls`, `cat`, `less`, Tab completion, history, pipes. If you have never used a shell, `learn` gives you a two-minute tour in the real thing. If you have, you will probably try `sudo` within the first ten seconds. That one is covered too.

It started as an evening project in October and grew well past what I planned. This post is about what is in it, how it is built, and what I learned.

## What you can do in it

### The boring part: me

The content commands are the reason the site exists, so they had to be good on their own:

- `about`, `experience`, `education`, `skills`, `projects` and `timeline` for the CV, and `cv --print` for a version you can actually print
- `articles` lists the posts on this blog, read live from its RSS feed and cached in the browser, so new posts show up without touching the terminal. `read -f` opens a whole post inside the terminal, in a pager
- `contact`, `linkedin`, `github`, and `qr` to put any of those on your phone
- `interview`: five questions, and how I would answer them

There is also a filesystem behind all of it. `~` holds the same content as files, and the rest of `/` is a fake but believable Linux system, with `/etc`, `/var/log`, a writable `/tmp` and dotfiles worth reading.

### The shell part

I did not want a fancy menu that happens to use a monospace font. If you type something you would type on a real system, it should mostly do what you expect. So it has:

- Pipes, redirects, `$()`, globs, shell variables, `$?`, aliases, and `sh`/`source` to run your own scripts from `/tmp`
- The coreutils you reach for without thinking: `grep`, `head`, `tail`, `sort`, `uniq`, `wc`, `diff`, `find`, `tree`, `xargs`, `seq`
- `sed` and `awk`, with addresses, ranges, `BEGIN`/`END`, `printf` and GNU's error messages
- `jq`, `sha256sum`, `base64`, `nano` as a working editor, and `man`, `tldr` and `--help` on every command, which agree with each other (the tests check that)
- Unknown flags give the GNU-style error with a `--help` hint, and typos get a suggestion: `cd expereince` asks whether you meant `experience/`

Over 160 commands in total. Not all of them are serious: there is `cowsay`, `sl`, `figlet`, `matrix`, `snake`, a `rubberduck` and a tiny Python interpreter, because Python was my first language and the terminal felt incomplete without it.

### The homelab

This is the part I am proudest of, and the part I really did not plan. Type `ssh homelab` and you are on a model of my own Docker host, the machine that runs most of what I write about on this blog. `docker ps` shows the stacks. `htop` is interactive. `grafana` draws the dashboards as sparklines, and `netmap` draws the whole network as a live map.

One of those containers is the terminal you are using. You can stop it. I will leave what happens next for you to find.

Behind the homelab sits a three-node Proxmox cluster (`ssh pve1`), with ZFS replication and HA, and behind that a Proxmox Backup Server. The things I wrote guides about here, like [offsite backups with PBS](/posts/2026/7/PBSHetzner/) and [Prometheus and Grafana](/posts/2026/5/PrometheusGrafanaMonitoring/), are things you can actually do in the terminal:

- A disk fills up and Grafana goes down mid-visit. Find out why, prune, and start it again
- Run `vzdump` yourself and see whether your backup passes the 3-2-1 check
- Restore a lost `prometheus.yml` from a VM backup, which really runs through the restore
- Take a node offline, watch HA move its guests, and bring it back with Wake-on-LAN. Or take the whole cluster down, if you are that kind of visitor

Meanwhile `cron` keeps running, I occasionally send a `wall` message, and `journalctl`, `auth.log` and `last` show your own logins and the damage you did. There is even a `tmux` session of mine you can attach to and watch me work, until I notice you.

The lab remembers its state across a reload, so the container you stopped is still stopped when you come back.

### Achievements, themes and other nonsense

There are 77 achievements. Some are the classics everyone tries (`rm -rf /`, `vim`, the Konami code, `sudo make me a sandwich`), some reward reading files you were not supposed to, and some only unlock on particular days or times. `hint` gives you a nudge without spoiling it, and `achievements --share` renders a card of your progress to download.

There are 17 themes (`theme`), from Dracula and Catppuccin to Commodore 64, PowerShell and an orange one for King's Day, plus `theme set accent #ff79c6` to build your own. `crt` makes it look like 1985. And the message of the day changes with the day of the week and with special days. It is Friday? Then read-only Friday is in effect.

## How it is built

### No framework, no build step

The whole thing is plain HTML, CSS and JavaScript modules. No React, no bundler, no `node_modules` at runtime. Clone the repository, serve the folder with anything static, and it runs:

```sh
docker compose up        # http://localhost:8080
python3 -m http.server   # works too
```

### A command is one function call

Every command registers itself with one call:

```js
def(names, group, description, run, { usage, flags })
```

From that single declaration the command gets `-h`/`--help`, `--version`, its line in `help`, Tab completion for its flags, and the GNU-style error for flags it does not declare. `completes(name, fn)` adds completion for arguments, like hostnames after `ssh` or container names after `docker stop`. Keeping all of that in one place is what made 160 commands manageable: a new command cannot forget its help text, because its help text is part of its definition.

### Load what people actually use

Most visitors never run `awk`, `figlet` or the Python interpreter, so those load on first use. `lazy.js` declares their names, help and flags up front, so `help` and Tab completion know about them, and the code itself is fetched the first time someone runs them. The homelab and the Proxmox cluster load on the first `ssh` or `docker`.

Everything the terminal needs to start is listed as a `modulepreload` in `index.html`, so the browser fetches it in parallel instead of discovering one import after another. The tests time the startup and fail when a module is missing from that list.

### No third parties in the critical path

The font (JetBrains Mono) is served from the site itself instead of Google Fonts. The only outside scripts are my own self-hosted stats, loaded asynchronously, so an unreachable stats host cannot hold up the terminal. `whoami` shows you what your browser tells every website you visit, which is more than most people expect.

The site is also a PWA: a service worker caches it, so it works offline and installs like an app.

## Testing every command

A site with this many moving parts breaks in creative ways, and I am not going to click through 160 commands before every push. So the repository has a test suite that drives the real page in a headless browser through Playwright:

- Every command and every flag it declares is run, and its `--help`, `man` page and `tldr` are checked against each other
- The interactive parts are tested by pressing keys: the pager, `htop`, `nano`, Tab completion, the history
- Every special day is tested by booting on a fake clock, so King's Day does not silently break in April
- Every achievement is unlocked in a fresh browser, which proves that every one of them is actually reachable

GitHub Actions runs the suite on every push, in Chromium, Firefox and WebKit, on desktop and on two phone profiles. Each browser runs in two shards side by side, the slow achievements and the rest, and the Playwright browsers come from a cache. `main` is only deployed to GitHub Pages when the required runs pass. A failed shard keeps a screenshot and the terminal's text as an artifact, which is usually enough to see what went wrong without running anything locally.

## Challenges & Learnings

🎭 **A fake system has to be consistent, not complete**: nobody notices that `apt` cannot install anything. Everybody notices when `docker ps` says a container is running and `journalctl` says you stopped it. Most of the work in the homelab went into a single shared state (`labstate.js`) that every command reads from, so `docker`, `htop`, `grafana`, the logs and the network map always tell the same story.

📏 **Real tools have strong opinions about edge cases**: implementing `sed` and `awk` "the way they work" turns out to mean implementing a lot of things I had never consciously noticed, like what `sed -n` does with `p` on a range, or exactly how GNU words an unknown option. Matching the real error messages was worth it: people trust a tool that fails the way they expect.

🧭 **WebKit reads text differently**: an empty line in WebKit's `innerText` is a newline, which made `cat -s` look as if it did not squeeze anything. The code was fine, the test was reading the page wrong. Running three engines in CI finds those differences before a visitor on an iPhone does.

🧪 **Tests are what let it grow**: the suite started small and is now around 1,500 lines. Without it I would have stopped adding things long ago, because every new feature in a shell touches parsing, completion and help at the same time. With it, a change either passes in five browsers or tells me exactly where it broke.

🧹 **Write the help text before the feature**: because a command's flags are declared in its definition, missing or outdated help shows up as a failing test. That turned documentation from something I would do later into something I could not skip.

## Next Steps

- Promote Firefox and WebKit from informational to required in CI, once they pass consistently
- More of the homelab: the [Authentik](/posts/2026/9/AuthentikTraefik/) and [Renovate](/posts/2026/9/RenovateAutodeploy/) setups from this blog would make good puzzles

## Conclusion

What started as "my CV, but in a terminal" became the most fun I have had building something for myself in years. It is a portfolio, a small Linux tutorial, an escape room for sysadmins and a test bed for writing JavaScript without a framework, all at once.

Go to [terminal.iantiemann.nl](https://terminal.iantiemann.nl), type `help`, and try something you would try on a real server. If you get stuck, `hint` is there. If you would rather read the source, the comment at the top of `index.html` has a word for you first.

💡 Found a bug, a command that is missing, or an achievement you think is impossible? Feel free to reach out!
