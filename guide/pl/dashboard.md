[Dokumentacja FlightDeck88](README.md)

# Obsługa panelu

Podgląd w Windows pokazuje panel w takiej postaci, w jakiej pojawia się na ekranie TURZX. Możesz w nim sprawdzić układ i dostosować wygląd.

## Odczytywanie danych

| Obszar | Co pokazuje |
| --- | --- |
| Stan nad podglądem | Połączenie z ekranem, stan źródła danych lotniczych oraz ustawiony punkt odniesienia, jeśli go wybrano. |
| Lewa strona panelu | Lokalny czas i datę, obciążenie i temperaturę CPU oraz GPU, a także użycie pamięci RAM i VRAM. Kreska oznacza brak odczytu. |
| Prawa strona panelu | Do trzech samolotów w pobliżu. Jeśli dane są dostępne, panel pokazuje znak wywoławczy, typ samolotu, trasę, prędkość, wysokość, odległość i kierunek lotu. Kody awaryjne **7500**, **7600** i **7700** mają pierwszeństwo i są wyróżnione. |

## Zmiana tła i kolorów

Otwórz **Ustawienia** pod podglądem i znajdź sekcję **Wygląd i ekran**. Przewiń w dół, jeśli część ustawień nie mieści się w oknie.

![Rozwinięte ustawienia z wyglądem po lewej, danymi lotniczymi i uruchamianiem pośrodku oraz punktem odniesienia po prawej](../screenshots/settings.png)

*Ustawienia wyglądu znajdują się w lewej kolumnie.*

1. Wybierz **Wybierz grafikę**. Użyj grafiki z folderu `Backgrounds` aplikacji lub wybierz własny plik JPEG, PNG, BMP, TIFF albo GIF.
2. Jeśli dostępny jest suwak **Położenie kadru**, przesuń go, aby zmienić fragment obrazu widoczny w podglądzie.
3. Wybierz **Kolory z obrazu**, aby utworzyć paletę na podstawie grafiki. Aby ręcznie ustawić kolor, kliknij próbkę **Tło**, **Napisy**, **Akcent** lub **Etykiety**.
4. Gdy FlightDeck88 sygnalizuje niski kontrast, rozjaśnij napisy lub wybierz ciemniejsze tło. Sprawdź podgląd po każdej zmianie.

## Ustawienia ekranu i temperatur

| Ustawienie | Działanie |
| --- | --- |
| **Jasność** | Reguluje jasność ekranu TURZX. |
| **Obróć ekran o 180°** | Odwraca obraz, gdy ekran jest zamontowany do góry nogami. |
| **Pokazuj temperatury CPU i GPU w °F** | Wyświetla temperatury w stopniach Fahrenheita zamiast Celsjusza. |

FlightDeck88 zapisuje zmiany automatycznie. Aby wrócić do początkowej konfiguracji, zobacz [Przywracanie ustawień domyślnych](manage-flightdeck88.md#przywracanie-ustawień-domyślnych).
