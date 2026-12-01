# Tracker

A pane beside the chat with two sections. Files lists everything in the project's shared folder, grouped by folder with counts, sizes and last change (Reel source code, fonts and uploads are left out). Artifacts lists the project's published artifacts with title, link and last update. It refreshes every minute, after file writes and publishes, and on the Refresh button. Type /tracker to open it.

## Install

```
/plugin marketplace add bconolly/bc-guides-mods
/plugin install tracker@bc-guides-mods
```

## Where it works

Mods load in the desktop app's **Code tab** and the terminal, not in project threads.

- **Files folder** (setting): the folder the Files list reads. Left empty, it uses `/mnt/project-files` in a cloud thread, or the session's folder in a local session. Change it in the plugin's settings.
- **Artifacts** come from the project's artifact list, which is only available in Sidegigs cloud threads. Elsewhere that section stays empty.

Licence: MIT.
