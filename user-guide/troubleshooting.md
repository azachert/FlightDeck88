[FlightDeck88 documentation](README.md)

# Troubleshoot FlightDeck88

Use the symptom or message shown in FlightDeck88 to find the next step.

## App launch

**Windows asks for .NET, or the app does not open.** Verify that the [.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) is installed. Extract the entire release ZIP, run `FlightDeck88.App.exe` from the extracted folder, and approve the administrator prompt.

**The window disappeared.** Check the Windows notification area and **Show hidden icons**. Right-click the FlightDeck88 icon and select **Open FlightDeck88**.

## Display and USB connection

| Message or symptom | What to check |
| --- | --- |
| **Port in use. Close TURZX.** | Exit the manufacturer app, including its notification area icon if present. Then select **Connect display** again. |
| **CT88INCH not detected** or **Display port not found** | Reconnect the display and try another USB data port or cable. Check Windows Device Manager for an unrecognized device. Retry the connection after Windows detects the display. |
| **Could not verify Rev C.** | Check that your display is a TURZX 8.8-inch Rev C, then reconnect it and retry. |
| The panel is dark or upside down | Check for **Connected to TURZX**, then adjust **Brightness** or **Rotate display 180°** under **Appearance and display**. |
| The dashboard stops updating on the panel | Select **Disconnect**, then **Connect display**. |

> [!WARNING]
> **Restart display** is available while connected. It closes the USB connection and restarts the TURZX. The display may fail to start correctly. If startup succeeds, select **Connect display** again.

## Readings, aircraft, and maps

| Message or symptom | What to check |
| --- | --- |
| A PC reading shows a dash | Check that the app is running as administrator. Available readings depend on the hardware and sensor access. |
| **No location selected** | [Choose an airport or enter coordinates](flight-data.md#set-a-reference-point). If you want automatic detection, check Windows location permissions. |
| No aircraft are shown | Check the reference point, internet connection, and feed status. A working feed may return an empty list when no aircraft are in range. |
| The map does not load | Check your internet connection. If you need to set the point now, use decimal coordinates under **Map location**. |
| FR24 stops | Check your API token, plan, and internet connection. Select **ADS-B** to use the default feed. |

## Recover from a settings error

1. Try [Restore defaults](manage-flightdeck88.md#restore-defaults).
2. If settings still fail to load, select **Exit** from the FlightDeck88 notification area menu.
3. In File Explorer, open `%LOCALAPPDATA%` and rename the `FlightDeck88` folder to keep a backup.
4. Launch FlightDeck88 again. The app starts with a fresh configuration.
