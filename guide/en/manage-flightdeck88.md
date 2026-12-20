[FlightDeck88 documentation](README.md)

# Manage FlightDeck88

Control when FlightDeck88 starts, how it runs in the background, and how you update or reset it.

## Start at sign-in

Open **Settings** and find **Startup** in the middle column.

On a first start, all three startup options are enabled by default. You can turn them off in Settings. Existing saved settings are retained when updating.

| Setting | What it does |
| --- | --- |
| **Start at sign-in** | Launches FlightDeck88 when you sign in to Windows. |
| **Connect to TURZX on startup** | Attempts to connect to the display when FlightDeck88 starts. |
| **Hide to tray on auto-start** | Starts FlightDeck88 in the Windows notification area when launched at sign-in. |

## Hide, disconnect, or exit

| To | Do this |
| --- | --- |
| Hide the window and keep updating the panel | Select **×** or minimize the window. |
| Reopen the window | Double-click the FlightDeck88 icon in the Windows notification area, or right-click it and select **Open FlightDeck88**. If the icon is out of sight, select **Show hidden icons** in Windows. |
| Turn off the panel and keep using the preview | Select **Disconnect** in FlightDeck88. |
| Turn off the panel and quit FlightDeck88 | Right-click the FlightDeck88 notification area icon and select **Exit**. |

## Update FlightDeck88

1. Open **Settings**, scroll to the bottom, and select **About FlightDeck88**. Select **Download latest version**.
2. Download the Windows setup EXE from **Assets** on the release page. Exit FlightDeck88 from the notification area before installing it.
3. Run the installer and select the same installation scope as before. It replaces an older Inno Setup installation. To change scopes, first disable **Start at sign-in** and uninstall the old copy from Windows Settings, then install the new one and re-enable startup if desired.

If you are moving from an older MSI or ZIP copy, disable **Start at sign-in** before exiting it. For an MSI installation, uninstall the old version in Windows Settings first. Install the new version, then re-enable startup if desired.

FlightDeck88 keeps settings and cache under `%LOCALAPPDATA%\FlightDeck88`, separate from the application files. The new copy uses your saved settings.

![About FlightDeck88 with the installed version and Download latest version link](../screenshots/about.png)

*About shows your installed version and opens the release page in your browser.*

## Restore defaults

Open **Settings**, scroll to the bottom, and select **Restore defaults**. This resets the configuration, including your background, colors, and saved reference point. FlightDeck88 may then try to detect your location again.

Restoring defaults also enables all three startup options, including **Start at sign-in**.

If settings still fail to load, see [Recover from a settings error](troubleshooting.md#recover-from-a-settings-error).
