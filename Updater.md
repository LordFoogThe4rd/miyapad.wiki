# Updater

Miyapad can check GitHub for new releases and help you upgrade. The About dialog shows your current version, lets you check for updates, and points you to the download or upgrade command.

---

## Checking for Updates

1. Click **About** in the sidebar.
2. Click **Check for Updates**.
3. If a newer version exists, the latest version turns green and a **Download** button appears.

The check fetches the latest release from GitHub. If you're connected to a Miyapad server, it goes through the server instead.

---

## Updating

### Standalone HTML

Click **Download** to open the GitHub release page. Download the latest `miyapad.html` and replace your old file.

### Server Distribution

The distribution includes update scripts inside the extracted folder:

- **Linux/macOS:** `./miyapad-update.sh`
- **Windows:** `.\miyapad-update.ps1`

Run the script from the install directory. It downloads the matching platform archive, stages it in a temp folder, copies the new files over the live install, and cleans up. After it finishes, restart the server.

---

## Related Pages

- [[Getting-Started]] — Installation options
- [[Server-Features]] — Other server features
