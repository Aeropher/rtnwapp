---
layout: post
title: "RightNow Is on Windows"
date: 2026-12-06 10:00:00 +0000
description: "RightNow is now on the Microsoft Store, listed as rtnw."
---

RightNow is now on Windows. It's on the Microsoft Store, listed as **rtnw** because someone already has "RightNow". Same app, same short name as the website.

[Get it from the Microsoft Store](https://apps.microsoft.com/detail/9MV8KT7D0ZC0)

## Why now

Honestly, because my work laptop stopped letting me open rtnw.app. One day it worked, the next day the organisation's filter had blocked it. I've raised a ticket (and I'm not trying to dodge it), but it's low priority and I suspect it'll take a while. And I use RightNow every day, so waiting it out wasn't an option.

A proper desktop app was always on the list anyway. This just moved it up.

## What it took

RightNow is built with Flutter, which can already produce a Windows app from the same code as the phone and web versions. So I assumed it would mostly just work. It mostly didn't, at first.

- The app sat there saying it was offline. The part of the database library that looks up server addresses was failing on Windows, so nothing could sync. One setting fixed it, but it took a while to find.
- It crashed on start-up because the reminders library needs its own Windows settings, which I'd never given it.
- A few features talk to my server through a library that has no Windows version at all, so on Windows the app now makes those calls itself.
- The crash reporting library doesn't exist on Windows either, and it was quietly swallowing errors, including one that stopped the window from ever appearing. That was a fun one.
- And the icon was wrong lol. Fixed before it went out.

## What's different on Windows

A couple of things don't work on the Windows app, at least to start with:

- **No push notifications.** Reminders that the app sets itself still pop up as normal Windows notifications. The ones that come from my server won't.
- **No crash reports.** If something breaks, I won't hear about it unless you tell me. So please do, on [GitHub](https://github.com/Aeropher/rtnwapp/issues).

Sync works the same as everywhere else. If you're on Premium and already use RightNow on your phone or the web, sign in and your tasks will be there.

It's a first version on a new platform, so I'd expect a few rough edges. If you hit one, let me know.
