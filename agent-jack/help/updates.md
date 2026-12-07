# Updates

> Check for a new Jack version, choose the update channel, and install a Desktop update.

**Settings › Updates** shows your Jack version and lets you check for a new one.

## How do I update Jack?
1. Open **Settings › Updates** and select **Check for Updates**.
2. In the Desktop app, select **Download Update** when one is available, then **Restart and Update**.
3. In a browser, select **Reload Talk** to load the newer Talk.

In a browser, Check for Updates only checks this Talk version. It cannot update a Desktop app.

## Consent: what does a Desktop update do?
- A download asks before it starts.
- Agent Jack never restarts itself. Only **Restart and Update** installs.
- Your data and the Agent Computer are kept. Desktop and the Agent Computer update separately.
- Only a code-signed packaged app can update itself.

Guardian Angel never installs an update or changes the channel.

## macOS asks to use the keychain after an update
After a Desktop update, macOS may ask to allow Agent Jack to use its keychain item. Select **Always Allow**. The item holds your Agent Jack sign-in on this Mac.

During the beta the app is not yet signed with an Apple Developer ID, so macOS can ask again after each update. If you select **Deny**, sign in again.

## Stable or Beta?
_Matching UI messages:_ `Sign in to change the update channel.`; `Update channel could not be accepted.`; `Update channel persistence is unavailable.`; `Update channel unavailable.`

**Stable — Released** is the normal channel. **Beta — Testing** gets test builds first. Only the account owner can change it.

## Update errors
_Matching UI messages:_ `Desktop updater unavailable.`; `Desktop update is not ready to download.`; `Desktop update is not ready to install.`; `Restart to Update is not ready.`; `Sign in to check for updates.`; `Talk app update status is unavailable.`; `Talk could not check for updates.`

- **Updater unavailable** or **not ready**: select **Check for Updates** again first.
- **Sign in to check for updates**: your session expired.
- **Could not check** or **status is unavailable**: try again later.

**Copy version info** copies the Desktop, Web and build versions for a bug report.
