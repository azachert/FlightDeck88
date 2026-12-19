[FlightDeck88 documentation](README.md)

# Manage FlightDeck88

Control when FlightDeck88 starts, how it runs in the background, and how you update or reset it.

## Start at sign-in

Open **Settings** and find **Startup** in the middle column.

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
2. Download the Windows ZIP from **Assets** on the release page and extract it. If you are switching folders and use **Start at sign-in**, turn that setting off in the old copy before you exit.
3. Exit the old copy from the notification area and run `FlightDeck88.App.exe` from the new files. Re-enable **Start at sign-in** if you turned it off.

FlightDeck88 keeps settings and cache under `%LOCALAPPDATA%\FlightDeck88`, separate from the application files. The new copy uses your saved settings.

![About FlightDeck88 with the installed version and Download latest version link](screenshots/about.png)

*About shows your installed version and opens the release page in your browser.*

## Restore defaults

Open **Settings**, scroll to the bottom, and select **Restore defaults**. This resets the configuration, including your background, colors, and saved reference point. FlightDeck88 may then try to detect your location again.

If settings still fail to load, see [Recover from a settings error](troubleshooting.md#recover-from-a-settings-error).
