[Dokumentacja FlightDeck88](README.md)

# Pierwsze kroki

Zainstaluj FlightDeck88, otwórz podgląd w Windows i podłącz ekran TURZX.

## Wymagania

| Wymaganie | Czego potrzebujesz |
| --- | --- |
| Komputer z Windows | Windows x64 i uprawnienia do uruchomienia aplikacji jako administrator. |
| Środowisko uruchomieniowe | [.NET 10 Desktop Runtime dla Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). |
| Ekran | **Ekran USB TURZX 8,8 cala, Rev C**, 1920 × 480. Podgląd w Windows i ustawienia działają również bez ekranu. |
| Dostęp do internetu | Potrzebny do pobierania danych lotniczych na żywo, wyszukiwania lotnisk i wczytywania kafelków mapy. |

[![Ekran TURZX 8,8 cala zamontowany wewnątrz komputera i wyświetlający FlightDeck88](../screenshots/turzx-88-display.jpg)](../screenshots/turzx-88-display.jpg)

*FlightDeck88 na ekranie TURZX 8,8 cala zamontowanym wewnątrz komputera.*

## Instalacja FlightDeck88

1. Zainstaluj [.NET 10 Desktop Runtime dla Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), jeśli jeszcze go nie masz.
2. Otwórz stronę [najnowszego wydania FlightDeck88](https://github.com/azachert/FlightDeck88/releases/latest). W sekcji **Assets** pobierz i otwórz plik `FlightDeck88-<version>-win-x64.msi`.
3. Wybierz **Only me** (tylko dla mnie) lub **Everyone who uses this computer** (dla wszystkich użytkowników tego komputera). Instalacja dla wszystkich wymaga zgody administratora. Domyślne foldery to odpowiednio `%LOCALAPPDATA%\Programs\FlightDeck88` i `C:\Program Files\FlightDeck88`.
4. Otwórz **FlightDeck88** z menu Start i zaakceptuj monit Windows o uprawnienia administratora.

Użyj strzałek na pasku tytułu, aby znaleźć i wybrać **Polski**. FlightDeck88 zapamięta ten wybór.

![Podgląd w Windows z wybranym językiem angielskim i widocznym przyciskiem Connect display](../screenshots/dashboard.png)

*Przed połączeniem z TURZX aplikacja pokazuje stan **Podgląd lokalny** (na zrzucie **Local preview**).*

## Podłączanie ekranu TURZX

1. Podłącz ekran jego kablem USB do portu komputera obsługującego przesyłanie danych.
2. Jeśli aplikacja producenta TURZX działa, zamknij ją także z obszaru powiadomień, jeśli ma tam ikonę. Dzięki temu FlightDeck88 będzie mógł użyć portu USB.
3. W FlightDeck88 wybierz **Połącz ekran**. Gdy pojawi się komunikat **Połączono z TURZX**, panel będzie wyświetlany na ekranie.

Jeśli obraz jest do góry nogami, włącz **Obróć ekran o 180°** w sekcji **Ustawienia** → **Wygląd i ekran**. W tej samej sekcji możesz ustawić **Jasność**.

Wybierz **Rozłącz**, aby wyłączyć ekran i zwolnić połączenie USB. Podgląd w Windows pozostanie otwarty.

## Następne kroki

- [Odczytaj dane i dostosuj panel](dashboard.md)
- [Ustaw punkt odniesienia, aby zobaczyć samoloty w pobliżu](flight-data.md#ustawianie-punktu-odniesienia)
- [Rozwiąż problemy z połączeniem ekranu](troubleshooting.md#ekran-i-połączenie-usb)
