[FlightDeck88 documentation](README.md)

# Get started

Install FlightDeck88, open the Windows preview, and connect your TURZX display.

## Check the requirements

| Requirement | What you need |
| --- | --- |
| Windows PC | Windows x64 and permission to run the app as administrator. |
| Desktop runtime | [.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). |
| Physical display | **TURZX 8.8-inch Rev C USB display**, 1920 × 480. The Windows preview and settings also work without the panel. |
| Internet access | Required for live flight data, airport lookup, and loading map tiles. |

[![A TURZX 8.8-inch display mounted inside a PC and showing FlightDeck88](../screenshots/turzx-88-display.jpg)](../screenshots/turzx-88-display.jpg)

*FlightDeck88 running on a TURZX 8.8-inch display installed inside a PC.*

## Install FlightDeck88

1. Install the [.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) if it is not already installed.
2. Open the [latest FlightDeck88 release](https://github.com/azachert/FlightDeck88/releases/latest). Under **Assets**, download `FlightDeck88-<version>-win-x64-setup.exe` and open it.
3. Choose **Install for me only** or **Install for all users**. The all-users installation asks for administrator approval. The default folders are `%LOCALAPPDATA%\Programs\FlightDeck88` and `C:\Program Files\FlightDeck88`, respectively.
4. Open **FlightDeck88** from the Start menu and approve the Windows administrator prompt.

To follow this guide in English, use the arrows in the title bar to find **English** and select it. FlightDeck88 remembers your selection.

![The Windows preview with English selected and the Connect display button visible](../screenshots/dashboard.png)

*The app shows **Local preview** before you connect the TURZX.*

## Connect the TURZX display

1. Connect the display to a USB data port on your PC using the display's USB cable.
2. Exit the TURZX manufacturer app if it is running, including its notification area icon if present. This frees the USB port for FlightDeck88.
3. In FlightDeck88, select **Connect display**. When **Connected to TURZX** appears, the dashboard is sent to the display.

If the panel is upside down, enable **Rotate display 180°** under **Settings** → **Appearance and display**. You can also adjust **Brightness** there.

Select **Disconnect** when you want to turn off the panel and release the USB connection. The Windows preview stays open.

## Next steps

- [Read and customize the dashboard](dashboard.md)
- [Set a reference point to see nearby aircraft](flight-data.md#set-a-reference-point)
- [Troubleshoot a display connection](troubleshooting.md#display-and-usb-connection)
