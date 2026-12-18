+++
title = "The No-GUI Computing Challenge"
date = 2026-12-18
description = "In this blog post, I share my experiences while attempting to work without a desktop environment in 2026."
+++

_Or "How I got my local library's IP banned from the internet."_

![Claude Code running in a TTY on an old laptop](cover.jpg)

My goal was to cut all visual distractions and try working only in the TTY like devs used to do.

I picked up an old laptop, installed Arch without a desktop environment, and took the plunge by going to the library.

Imagine having only a terminal session, an internet connection, and a lot of work to do.

<!-- more -->

At that point, I could only look up package descriptions with Pacman -Ss. That is the only "internet" available on a fresh install.

I struggled for 30 minutes to find a TUI browser, and quickly realized that access to information was nearly impossible.

There's no way to check GitHub stars, open issues, or people's opinions on a project. For every package, I had to download it, try it, remove it, and repeat. I had to form my own opinions at the cost of time spent.

I went with the Chawan browser but ran into a problem with that too, because most websites aren't really made for text.

I wanted something better to browse the ArchWiki. While searching Pacman (or Yay), I found that archwiki-tui-git was easy to navigate and the information was clearly laid out. However, not long after I started using it, wiki.archlinux.org stopped loading, and I couldn't access it on my phone either. It appeared that the library IP address was no longer welcome on wiki.archlinux.org.

The Arch forums were still reachable, so I started logging in to report this and quickly got the library banned there too.

It seemed like Anubis (or Cloudflare) really didn't like terminal browsers. That sucked, but website owners are swamped by AI crawlers, so it's kind of understandable.

Then it hit me - LLMs can rescue my workday. It's ironic that I had to use the same technology that was the reason I got banned left and right.

LLMs already contain all the information I can't get to on the "open" web, and their primary mode of communication is plain text.

It took me 20 minutes to type Claude's Oauth token from my phone.

It was very smooth after that. I used Zellij for a window manager and installed:
- AERC for mail
- Weechat + Weeslack to open Slack. (Claude Slack MCP could work too.)
- glab to not have to look at Gitlab from a text-only browser.
- Fresh Editor for an IDE

I then got to work and actually had a productive day. It was the reverse of the computer use demos that are popular now. 

Instead of talking to the computer and looking at what it does, all I had to do was type and read. I got no desktop notifications and no social media. In fact, watching a video or looking at a picture is next to impossible, and algorithmic feeds are worlds away.

But all of that wasn't without downsides like:
- No meetings of any kind. Slack, Teams, and Meet are no-go's unless you use your phone.
- Taking a screenshot is impossible.
- Looking at a screenshot is nearly impossible, but I found that it can be done with Wayland and Kitty, or by asking Claude to describe it like I'm blind.
- UI work is impossible. Only API development, unit tests, server admin and text communication are available.

Despite all that, I had a fun, different, and unusual workday. If someone tries this challenge, please let me know. I'd love to hear your experience.
I'm now considering splitting my work into text/non-text and going to the library more often.

P.S. The bans were lifted a week or two later.