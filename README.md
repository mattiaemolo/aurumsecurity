<p align="center">
  <img src="assets/social.png" alt="AurumSecurity — Discord Anti-Nuke Bot banner" width="100%">
</p>

# AurumSecurity — Discord Anti-Nuke Bot

A Discord protection bot with a web dashboard and a Components V2 panel builder.

| Status | Year | Role |
|---|---|---|
| In development | 2026 | Developer |

## About

AurumSecurity protects Discord servers from mass-destructive actions, such as many roles, channels, webhooks or bots being added or removed in a short time, and mass kicks or bans. When a rule trips, the bot can reverse the action where Discord allows it. Whitelists, a log channel and per-action thresholds are configurable.

It is built on an open-source anti-nuke bot, extended by me with a web dashboard, a Components V2 panel builder and AurumMC network integration. The dashboard handles settings and staff management, and the panel builder renders text, media, containers, buttons and select menus, with placeholders filled in at send time.

The Jest tests cover the dashboard routes and the enforcement logic, so rule changes are checked before they go live.

## Highlights

- Anti-nuke rules per action type, with thresholds, whitelists and a log channel
- Automatic reversal of flagged actions where Discord allows it
- Web dashboard for settings and staff management
- Components V2 panel builder: text, media, containers, buttons and select menus
- Jest tests for the dashboard routes and the enforcement logic

## Stack

- Languages: JavaScript, EJS, CSS
- Tools: discord.js 14, Express, EJS, Mongoose, Jest, node-cron

## Previews

![AurumSecurity preview](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
