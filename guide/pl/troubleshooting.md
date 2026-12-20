[Dokumentacja FlightDeck88](README.md)

# Rozwiązywanie problemów z FlightDeck88

Odszukaj objaw lub komunikat z FlightDeck88, aby ustalić, co zrobić.

## Uruchamianie aplikacji

**Windows prosi o .NET lub aplikacja się nie otwiera.** Zainstaluj [.NET 10 Desktop Runtime dla Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) i w razie potrzeby ponownie uruchom instalator. Otwórz FlightDeck88 z menu Start i zaakceptuj monit o uprawnienia administratora.

**Okno zniknęło.** Sprawdź obszar powiadomień Windows i sekcję **Pokaż ukryte ikony**. Kliknij prawym przyciskiem myszy ikonę FlightDeck88 i wybierz **Otwórz FlightDeck88**.

## Ekran i połączenie USB

| Komunikat lub objaw | Co sprawdzić |
| --- | --- |
| **Port zajęty. Zamknij TURZX.** | Zamknij aplikację producenta, także z obszaru powiadomień, jeśli ma tam ikonę. Następnie ponownie wybierz **Połącz ekran**. |
| **Nie wykryto CT88INCH.** lub **Brak portu obrazu.** | Podłącz ekran ponownie i spróbuj użyć innego portu USB obsługującego przesyłanie danych lub innego kabla. Sprawdź w Menedżerze urządzeń Windows, czy nie ma nierozpoznanego urządzenia. Ponów próbę po wykryciu ekranu przez Windows. |
| **Nie potwierdzono Rev C.** | Sprawdź, czy masz ekran TURZX 8,8 cala w wersji Rev C, po czym podłącz go ponownie i spróbuj jeszcze raz. |
| Ekran jest ciemny lub obraz jest do góry nogami | Sprawdź, czy widzisz stan **Połączono z TURZX**, a następnie zmień **Jasność** lub **Obróć ekran o 180°** w sekcji **Wygląd i ekran**. |
| Panel na ekranie przestaje się aktualizować | Wybierz **Rozłącz**, a następnie **Połącz ekran**. |

> [!WARNING]
> Funkcja **Resetuj panel** jest dostępna po połączeniu z ekranem. Zamyka połączenie USB i ponownie uruchamia TURZX. Ekran może się nie uruchomić poprawnie. Jeśli się uruchomi, ponownie wybierz **Połącz ekran**.

## Odczyty, samoloty i mapy

| Komunikat lub objaw | Co sprawdzić |
| --- | --- |
| Zamiast odczytu z komputera widać kreskę | Sprawdź, czy aplikacja działa z uprawnieniami administratora. Dostępne odczyty zależą od sprzętu i dostępu do czujników. |
| **Nie wybrano lokalizacji** | [Wybierz lotnisko lub wpisz współrzędne](flight-data.md#ustawianie-punktu-odniesienia). Jeśli chcesz użyć automatycznego wykrywania, sprawdź uprawnienia do lokalizacji w Windows. |
| Brak samolotów | Sprawdź punkt odniesienia, połączenie z internetem i stan źródła danych. Działające źródło może zwrócić pustą listę, jeśli w zasięgu nie ma samolotów. |
| Mapa się nie wczytuje | Sprawdź połączenie z internetem. Aby od razu ustawić punkt, wpisz współrzędne dziesiętne w opcji **Punkt na mapie**. |
| FR24 przestaje działać | Sprawdź token API, plan i połączenie z internetem. Wybierz **ADS-B**, aby wrócić do domyślnego źródła. |

## Naprawa błędu ustawień

1. Spróbuj [przywrócić ustawienia domyślne](manage-flightdeck88.md#przywracanie-ustawień-domyślnych).
2. Jeśli nadal nie można wczytać ustawień, wybierz **Zakończ** z menu FlightDeck88 w obszarze powiadomień.
3. W Eksploratorze plików otwórz `%LOCALAPPDATA%` i zmień nazwę folderu `FlightDeck88`, aby zachować kopię zapasową.
4. Uruchom ponownie FlightDeck88. Aplikacja wystartuje z nową konfiguracją.
