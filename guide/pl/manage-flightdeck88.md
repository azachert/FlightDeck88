[Dokumentacja FlightDeck88](README.md)

# Zarządzanie FlightDeck88

Skonfiguruj uruchamianie i pracę w tle, aktualizuj aplikację lub przywróć ustawienia domyślne.

## Uruchamianie po zalogowaniu

Otwórz **Ustawienia** i znajdź sekcję **Uruchamianie** w środkowej kolumnie.

Przy pierwszym uruchomieniu wszystkie trzy opcje są domyślnie włączone. Możesz je wyłączyć w ustawieniach. Podczas aktualizacji zapisane ustawienia zostają zachowane.

| Ustawienie | Działanie |
| --- | --- |
| **Uruchamiaj po zalogowaniu** | Uruchamia FlightDeck88 po zalogowaniu do Windows. |
| **Połącz z TURZX przy starcie** | Próbuje połączyć się z ekranem przy uruchomieniu FlightDeck88. |
| **Przy autostarcie ukryj w zasobniku** | Po automatycznym uruchomieniu przy logowaniu FlightDeck88 działa w obszarze powiadomień Windows. |

## Ukrywanie okna, rozłączanie i zamykanie aplikacji

| Cel | Czynność |
| --- | --- |
| Ukryj okno i nadal aktualizuj panel | Kliknij **×** lub zminimalizuj okno. |
| Otwórz ponownie okno | Kliknij dwukrotnie ikonę FlightDeck88 w obszarze powiadomień Windows albo kliknij ją prawym przyciskiem myszy i wybierz **Otwórz FlightDeck88**. Jeśli ikony nie widać, wybierz w Windows **Pokaż ukryte ikony**. |
| Wyłącz ekran i nadal korzystaj z podglądu | Wybierz **Rozłącz** w FlightDeck88. |
| Wyłącz ekran i zamknij FlightDeck88 | Kliknij prawym przyciskiem myszy ikonę FlightDeck88 w obszarze powiadomień i wybierz **Zakończ**. |

## Aktualizacja FlightDeck88

1. Otwórz **Ustawienia**, przewiń na dół i wybierz **O FlightDeck88**, a następnie **Pobierz najnowszą wersję**.
2. Pobierz instalator EXE dla Windows z sekcji **Assets** na stronie wydania. Przed instalacją zamknij FlightDeck88 z obszaru powiadomień.
3. Uruchom instalator i wybierz ten sam zakres instalacji co poprzednio. Instalator zastąpi starszą wersję zainstalowaną przez Inno Setup. Aby zmienić zakres, najpierw wyłącz **Uruchamiaj po zalogowaniu** i odinstaluj starą wersję w ustawieniach Windows. Zainstaluj nową wersję i w razie potrzeby ponownie włącz autostart.

Jeśli przechodzisz ze starszej wersji MSI lub ZIP, wyłącz w niej **Uruchamiaj po zalogowaniu** przed zamknięciem aplikacji. Wersję MSI odinstaluj najpierw w ustawieniach Windows. Następnie zainstaluj nową wersję i w razie potrzeby ponownie włącz autostart.

FlightDeck88 przechowuje ustawienia i pamięć podręczną w `%LOCALAPPDATA%\FlightDeck88`, osobno od plików aplikacji. Nowa wersja korzysta z zapisanych ustawień.

![Okno informacji o FlightDeck88 z zainstalowaną wersją i odnośnikiem do pobrania najnowszego wydania](../screenshots/about.png)

*Okno **O FlightDeck88** pokazuje zainstalowaną wersję i pozwala otworzyć stronę wydania w przeglądarce.*

## Przywracanie ustawień domyślnych

Otwórz **Ustawienia**, przewiń na dół i wybierz **Przywróć domyślne**. Spowoduje to zresetowanie konfiguracji, w tym tła, kolorów i zapisanego punktu odniesienia. FlightDeck88 może wtedy ponownie spróbować wykryć lokalizację.

Przywrócenie ustawień domyślnych włącza też wszystkie trzy opcje uruchamiania, w tym **Uruchamiaj po zalogowaniu**.

Jeśli nadal nie można wczytać ustawień, zobacz [Naprawa błędu ustawień](troubleshooting.md#naprawa-błędu-ustawień).
