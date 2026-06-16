# Autostart — MeeyausenRushBot

The bot runs as a macOS **LaunchAgent**, which starts it automatically when you log in and restarts it if it crashes.

## Plist location

```
~/Library/LaunchAgents/com.jortiz.meeyausenrushbot.plist
```

---

## Stop the bot and disable autostart

```bash
launchctl unload ~/Library/LaunchAgents/com.jortiz.meeyausenrushbot.plist
```

This kills the running process and prevents it from launching on next login.

---

## Start the bot and enable autostart

```bash
launchctl load ~/Library/LaunchAgents/com.jortiz.meeyausenrushbot.plist
```

This starts the process immediately and re-enables launch-at-login.

---

## Check whether the bot is currently running

```bash
pgrep -fl "MeeyausenRushBot/bot.py"
```

Returns the PID if running, nothing if stopped.

---

## Logs

stdout and stderr both write to:

```
/Users/jortiz/dev/github/MeeyausenRushBot/log.txt
```

Tail live output with:

```bash
tail -f /Users/jortiz/dev/github/MeeyausenRushBot/log.txt
```
