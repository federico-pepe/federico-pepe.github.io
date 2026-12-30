---
layout: post
title: "VST3 plugins on Push 3 Standalone with Custom UI: Surge XT, u-he Diva, JE-8086, OsTIrus, NodalRed2x"
date: 2026-12-04 16:21:25 +0100
categories: ["Ableton Push", "Max for Live"]
tags: ["Push Hack", "Push 3 Standalone", "VST3", "Max for Live", "Surge XT", "u-he Diva"]
lang: en
description: "How I got VST3 plugins like Surge XT and u-he Diva running on Ableton Push 3 Standalone, with custom UIs built on the new Max for Live Custom Display API."
---

Push Hack is an unofficial community project and is not affiliated with Ableton. If you want to read more about how it started, have a look at my [previous post]({% post_url 2026-08-16-ableton-push-hack %}).

Thanks to AI-assisted coding tools, the project is moving fast and I'm adding new features based on the feedback I get from the [Push Hacker Discord Server](https://discord.com/invite/8y6aYxy9nU). When I published my first video, I received a lot of requests about adding support for third-party plugins, so I started looking into it.

The discovery process hasn't been hard. AbletonOS, the Linux distribution that runs on Push Standalone, already supports Linux-compatible VST3 plugins. I just had to create a new `~/.vst3` folder and copy the plugins into it. Then I had to enable VST plugin scanning as you normally do in Live's Preferences. That setting is hidden on Push, so I added a flag to Push Manager that enables it. Push's browser doesn't show the "Plugins" section either, so Push Manager's "Browser" section now lets you load plugins directly on MIDI tracks.

I started by testing free plugins, as it's not easy to manage authorization on Push Standalone, but I was also able to successfully install and authorize u-he's Diva by following the same steps that I did on my Linux laptop (it's just a matter of copying the license file into the right folder).

Now, the main problem to solve was to display the right controls. I used the *Options.txt* flag `-_PluginAutoPopulateThreshold=32`, which worked great with Airwindows plugins, which have a limited number of controls, but didn't work at all with Surge XT, since it has 1000+ controls.

I was lucky because while I was working on this, Ableton released a new Custom Display API for Max for Live in a Live 13 beta. It lets a device draw its own interface on Push's screen. I immediately started working with it and created some Max for Live wrappers that can expose multiple parameters and draw a custom UI.

I made a video to show how this works with Surge XT, u-he Diva, and The Usual Suspects' JE-8086, OsTIrus and NodalRed2x.

{% youtube "https://www.youtube.com/watch?v=4NWmy-6JPrU" %}
