# Roblox Account Manager (fork)

A Windows program for keeping many Roblox accounts in one place and running several of them at once without the PC grinding to a halt. It is a rewrite for .NET 10 of [Roblox Account Manager 3.7.2](https://github.com/ic3w0lf22/Roblox-Account-Manager) by ic3w0lf22, built around the same idea and the same account file formats.

**Download:** the newest `RamAccountManager.exe` is on the [Releases page](https://github.com/PixelNoctis/Roblox-Account-Manager-Fork-/releases/latest). This repository only hosts the compiled program.

## What you need

- Windows 10 or 11, 64-bit
- The [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0). Nothing else: no WebView2, no extra DLLs.

## Install

1. Download `RamAccountManager.exe` from the latest release.
2. Run it. If it is not in a folder of its own, it creates a `Roblox Account Manager` folder next to itself, moves itself and its data files in, restarts from there and tells you where it went. The old exe is removed afterwards, and the old copies of your data are kept in `Backup\before-move`.
3. To keep accounts from the original program, copy `AccountData.json`, `RAMSettings.ini` and `RecentGames.json` next to the exe before the first start.
4. A short setup window appears on a fresh install. Every option in it starts off, and skipping it leaves everything off.

## What it does

- Add accounts by logging in (username and password in a real Edge or Chrome window, where you finish any captcha yourself) or by pasting cookies. You can also create new accounts the same way.
- Grouped, searchable list with aliases, descriptions, online status and last-used time. Drag to reorder inside a group; the mouse wheel scrolls smoothly.
- Join a place, a specific server, a private server or follow a player, with one account or many at once.
- Server browser, recent games, several Roblox windows at once, and a frame rate limit.
- A **main account** that is pinned to the top and never limited. *Close all except main* closes every other Roblox window.
- Anti-AFK (automatic or hotkey mode), window position memory, an optional local API, and a password lock for the account file.

## Running many accounts: the two performance options

Both are off until you choose them.

**Performance Mode** is one switch. For every account except your main account it turns on Windows Efficiency Mode, the lowest CPU, memory and graphics-card priority, a limit on how many processor cores they share, and hands unused memory back. It also writes a set of low-graphics Roblox FastFlags for those accounts before they start (texture quality 0, no anti-aliasing, grass off, lowest rendering quality, and so on) and removes them again when you switch it off. A window you click is returned to normal speed while you use it.

**Better Main Account Priority** does the opposite for the account you play on: CPU priority and graphics-card share go to Above Normal, memory priority to the highest level Windows has, and power throttling is turned off. It works together with Performance Mode and never applies the restrictions above to the main account. It needs a main account to be set.

Windows may refuse some of these for Roblox processes, and Above Normal for the graphics-card share may need administrator rights. The Roblox tab shows, per technique, what worked and what was refused.

## Updates

The program checks this repository's Releases page **every time it starts** and installs a newer version by itself. It keeps the old version in the `Backup` folder and puts it back if the new one does not start. It only accepts the file from this repository's releases, checks its size, hash and version, and never touches your accounts or settings. There is no switch to turn the check off. *Settings, General, Check for updates now* does it on demand.

If a version is ever found to be bad, it can be withdrawn: that copy shows a message, closes and removes only its own program file. Your data stays.

## Your data

Accounts are stored encrypted (Windows-protected by default, or password-locked). If the program cannot read the account file it does not overwrite it. A backup copy is refreshed regularly, and saves go through a temporary file.

## Status

This is a young rewrite and has not had much time on real machines. The performance techniques and the self-update talk to Windows directly and are the parts most worth watching. If something misbehaves, *More, Show log* has the details. Please report problems on the [Issues](https://github.com/PixelNoctis/Roblox-Account-Manager-Fork-/issues) page, with the log lines around it.

## Credit

Based on [Roblox Account Manager](https://github.com/ic3w0lf22/Roblox-Account-Manager) by ic3w0lf22.
