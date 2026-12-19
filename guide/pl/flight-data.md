[Dokumentacja FlightDeck88](README.md)

# Konfiguracja danych lotniczych

Wybierz obszar wyszukiwania samolotów, źródło danych i sposób ich wyświetlania na panelu.

## Ustawianie punktu odniesienia

Punkt odniesienia wyznacza środek obszaru wyszukiwania lotów. Przy pierwszym uruchomieniu FlightDeck88 może użyć dostępu do lokalizacji w Windows, aby wybrać pobliskie lotnisko. Aby samodzielnie ustawić lub zmienić punkt, otwórz **Ustawienia** → **Punkt odniesienia**.

| Sposób | Kroki |
| --- | --- |
| Kod lotniska | Wybierz **Lotnisko**. Wpisz trzyliterowy kod IATA, np. `WRO`, lub czteroliterowy kod ICAO, np. `EPWR`. Wybierz **Szukaj** lub naciśnij **Enter**. |
| Punkt na mapie | Wybierz **Punkt na mapie**, a następnie kliknij na mapie wybrane miejsce. Użyj przycisków **+** i **−**, aby zmienić powiększenie. |
| Współrzędne geograficzne | Wybierz **Punkt na mapie**. Wpisz szerokość i długość geograficzną w stopniach dziesiętnych, oddzielając je przecinkiem, np. `51.11, 17.03`. Wybierz **Pokaż** lub naciśnij **Enter**. Współrzędne można podać również wtedy, gdy kafelki mapy są niedostępne. |

![Wybrana opcja punktu na mapie z przykładowymi współrzędnymi i przyciskiem Show](../screenshots/reference-point.png)

*Najpierw wpisz szerokość, potem długość geograficzną. Znak minus oznacza szerokość południową lub długość zachodnią.*

## Wybór źródła danych lotniczych

W sekcji **Ustawienia** → **Dane lotnicze** wybierz **ADS-B**, aby korzystać z domyślnego źródła online. Nie wymaga ono tokena API.

Aby korzystać ze swojego planu Flightradar24 API, wypełnij pole **Token API FR24**, wybierz **FR24** i przed wyrażeniem zgody przeczytaj komunikat o kosztach. Aplikacja przechowuje token w pamięci i w każdej nowej sesji ponownie prosi o zgodę. Aby wrócić do źródła domyślnego, wybierz **ADS-B**.

> [!IMPORTANT]
> Zapytania FR24 mogą powodować naliczenie opłat zgodnie z Twoim planem API. FlightDeck88 pobiera pozycje co 120 sekund oraz po zapisaniu nowego punktu odniesienia. Rozliczenie obejmuje cały prostokąt opisany na obszarze wyszukiwania o promieniu 200 km.

## Jednostki i oznaczenia lotnisk

| Ustawienie | Opcje |
| --- | --- |
| Odległość | **mi** lub **km**. |
| Prędkość i wysokość | **kt / ft** lub **km/h / m**, niezależnie od jednostki odległości. |
| Oznaczenia lotnisk | **IATA**, **ICAO** lub **Nazwy**, jeśli źródło udostępnia te dane. |
| Promień wyszukiwania | Stały promień 200 km, około 124 mi, wokół punktu odniesienia. |

## Testowanie alertu

W sekcji **Ustawienia** → **Dane lotnicze** wybierz **Test alertu** obok opcji **Alerty 7x00**. FlightDeck88 wyświetli przykładowe samoloty i przez 10 sekund będzie wyróżniać symulowany alert **7700**. Wybierz **Zakończ test**, aby zakończyć wcześniej.

Test działa bez punktu odniesienia, tokena FR24 i podłączonego ekranu.

![FlightDeck88 z trzema przykładowymi samolotami i wyróżnionym alertem 7700](../screenshots/test-alert.png)

*Stan **TEST** oznacza dane przykładowe. Czerwony wiersz wskazuje symulowany alert.*
