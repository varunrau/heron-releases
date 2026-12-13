# Heron

Heron is a Mac app that shows your Schwab accounts, finds cash-secured puts to sell, and can ask Claude to analyze them. It never places trades. This page has its downloads and signed updates.

## Install

You need macOS 14 or later and a Schwab brokerage account.

1. Download [Heron-macOS.zip](https://github.com/varunrau/heron-releases/releases/latest/download/Heron-macOS.zip) and unzip it.
2. Move Heron to your Applications folder and open it.
3. Follow the Setup Guide in the zip. You'll create your own Schwab developer app, which Schwab has to approve and can take a few days.

After that, Heron offers new versions itself and asks before installing them. The other files in each release are for the updater.

## Install with an AI agent

If you use an agent that can run commands on your Mac, such as Claude Code, you can give it this prompt:

```text
Help me install and set up Heron, a Mac app that shows my Schwab accounts and
finds cash-secured puts. Take it one step at a time and wait for me whenever I
need to do something.

Safety rules:
- Never ask me to paste my Schwab app key, app secret, password, or the address
  Schwab sends me to after sign-in. I'll enter those into Heron or Schwab
  myself. Don't read my keychain, or screenshots that show them.
- Don't turn off or work around any macOS security setting, and don't remove
  quarantine flags. If a check below fails, stop and tell me.
- Don't use sudo. Ask before you install anything or replace an existing Heron.

1. Check that I have macOS 14 or later.

2. Download only from this address, into a new empty folder, and unzip it:
   https://github.com/varunrau/heron-releases/releases/latest/download/Heron-macOS.zip

3. Before opening the app, check it:
   - `codesign --verify --deep --strict` on Heron.app passes.
   - `codesign -dvv` shows Identifier=com.varunrau.heron and
     TeamIdentifier=2T4Z7K8TAX.
   - `spctl --assess --type execute --verbose` says "accepted" and
     "source=Notarized Developer ID".

4. If Heron is already installed, ask me to quit it. Then move Heron.app to
   /Applications and open it.

5. Read "Setup Guide.html" from the zip and guide me through it:
   - Creating my own Schwab developer app. Approval can take a few days, so
     help me pick up from here later if needed.
   - Connecting Schwab in Heron. I do the sign-in myself.
   - Optional: Claude analysis. Check whether Node.js 18.14 or later and Claude
     Code are installed, and help me install what's missing from the official
     sites. I run `claude auth login` myself. Tell me first that analysis sends
     my balances, positions, watchlist notes and market data to Anthropic.

6. At the end, tell me what's done and what's still waiting on me.
```
