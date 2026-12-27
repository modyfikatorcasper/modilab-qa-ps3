![ModiLab QA PS3](images/pl/cover.png)

# ModiLab QA PS3 · 1.0.0-beta.1

[English](README.md) · [Polski](README.pl.md) · [Galeria funkcji](GALERIA.md) · [Informacje o wydaniu](RELEASE.md)

ModiLab QA PS3 to narzędzie diagnostyczne opracowane na potrzeby naszego serwisu i testowane na rzeczywistych konsolach PlayStation 3. Pomaga serwisantom i hobbystom wytypować sekcję wymagającą sprawdzenia oraz porównać stan konsoli przed naprawą i po niej.

**Pierwsza darmowa beta.** Repozytorium zawiera pliki do pobrania, dokumentację i informacje o znanych problemach. Kod źródłowy aplikacji nie jest publiczny. ModiLab QA PS3 to odrębna aplikacja, a nie custom firmware ani oficjalne narzędzie serwisowe Sony. Grafiki w galerii są renderami przygotowanymi do prezentacji interfejsu; odczyty są przykładowe, a nie rzeczywistymi wynikami testów sprzętu.

## Trzy najważniejsze funkcje

- **Wykrywanie Frankensteina:** porównaj wykryty wariant RSX 40 lub 65 nm z konfiguracją fabryczną. Przydatne przy sprawdzaniu konsoli, w której mógł być wymieniany RSX.
- **Max Load NEC/TOKIN:** test intensywnie obciąża CELL oraz RSX. Stworzyliśmy go, aby wykrywać niestabilność związaną z sekcją NEC/TOKIN. Jeżeli konsola wyposażona w te kondensatory wyłącza się podczas próby, zacznij diagnostykę od tej sekcji.
- **DualShock 3:** sprawdź fabryczną konfigurację układu kalibracji analogów 3-pin lub 4-pin przez USB, bez rozbierania pada. Rozpoznasz wersję fabrycznie wykorzystującą analogi magnetyczne; po wcześniejszej naprawie w padzie mogą być inne moduły.

| Frankenstein | Max Load NEC/TOKIN | DualShock 3 |
|---|---|---|
| ![Frankenstein](images/pl/frank.png) | ![Max Load](images/pl/max-load.png) | ![DualShock 3](images/pl/sticks.png) |

## 13 modułów diagnostycznych

| Moduł | Co możesz sprawdzić |
|---|---|
| SYSCON i logi | Historia błędów, dekoder kodów i wskazówki, od której sekcji zacząć diagnostykę. |
| Informacje o konsoli | Model, płyta, RSX, firmware, czas pracy, liczba uruchomień i dostępne informacje sprzętowe. |
| Dysk / SMART | Własny dekoder SMART, stan dysku i porównanie czasu pracy dysku oraz konsoli. Osobny test pliku sprawdza prędkość zapisu i odczytu. |
| CELL ↔ RSX | Poprawność komunikacji procesora z układem graficznym. |
| Pamięć | XDR, VRAM RSX i lokalna pamięć SPU w zakresie objętym testem. |
| Power Test | Czy konsola wytrzymuje szybkie zmiany obciążenia. |
| Tester kontrolera | Przyciski, analogi, drift, nacisk, czujniki, bateria, diody i wibracje, zależnie od kontrolera. |
| PS1 / PS2 | Grafika i zgodność wsteczna oraz RDRAM na obsługiwanym sprzęcie PS2. Jeśli test na modelu z fizycznym sprzętem PS2 nie przechodzi, zacznij od sekcji PS2. |
| Kopia flash | Kopia dostępnego obszaru pamięci flash na obsługiwanych konfiguracjach. |
| Obraz i dźwięk | Tryby HDMI, plansze kolorów, ruch, grafika 3D oraz lewy i prawy kanał audio. |
| Save Reports | Zapis raportu diagnostycznego na USB lub dysku konsoli. |
| Compare Results | Porównanie temperatur i pracy wentylatora przed naprawą i po niej. |
| Full Test | Automatyczna kontrola podstawowych funkcji w siedmiu etapach. |

| SYSCON | Dysk / SMART |
|---|---|
| ![Historia SYSCON](images/pl/syscon.png) | ![Dysk i SMART](images/pl/quick5.png) |

## Przed i po naprawie

Czy wymiana pasty faktycznie pomogła, czy po prostu wentylator działa szybciej? Zapisz wynik testu przed serwisem i powtórz ten sam profil w porównywalnych warunkach po naprawie. Zestaw temperatury CELL i RSX z nadmuchem.

![Porównanie wyników](images/pl/pair.png)

Aplikacja udostępnia historię temperatur, profile obciążenia, w tym Max Load, oraz sterowanie wentylatorem i odczyty zegarów na zgodnych systemach. Zobacz [pełną galerię](GALERIA.md).

## Zgodność i beta

Aplikację sprawdzaliśmy na rzeczywistych konsolach CECHA, CECHC, CECHJ, CECHL, CECH-2004B, CECH-2504 oraz CECH-3000, również japońskich, na firmware 4.93 w środowiskach HEN, HEN + FrameShift, CFW Evilnat i qCFW. Dostępność poszczególnych funkcji zależy od konsoli i środowiska. Testy PS1/PS2 w tej becie wymagają obsługiwanej konfiguracji pełnego CFW z Cobrą; nie są dostępne pod HEN ani qCFW. W zwykłym HEN bez aktywnego dostępu LV1 odczyt i regulacja zegarów RSX są ograniczone; regulacja nie jest dostępna. Funkcja zmiany zegarów działa w testowanym środowisku HEN + FrameShift z aktywnym LV1.

[Pobierz ModiLab QA PS3 – 1.0.0-beta.1 (PKG)](https://github.com/modyfikatorcasper/modilab-qa-ps3/releases/download/v1.0.0-beta.1/ModiLab-QA-PS3-1.0.0-beta.1.pkg) · [Strona wydania](https://github.com/modyfikatorcasper/modilab-qa-ps3/releases/tag/v1.0.0-beta.1)

Zobacz [informacje o wydaniu i znane problemy](RELEASE.md).

## Podziękowania dla społeczności

Szczególne podziękowania dla **Kafuu, Zaxo, aldostools (webMAN MOD), deank, Sage (FrameShift), Joonie, zespołu PS3HEN, aomsin2526, Evilnat, mohasi oraz Calyps0man**. Dziękujemy również wszystkim twórcom, badaczom, testerom i serwisantom, dzięki którym scena PS3 nadal żyje. Dziękujemy Lewemu, całemu naszemu zespołowi i wszystkim, którzy pomagali, podpowiadali i wspierali naszą pracę.

Szczególne podziękowania dla **serwisu Modibox** za udostępnienie sprzętu i zaplecza do testów.

## Zgłaszanie błędów i kontakt

Znalazłeś błąd albo otrzymałeś nietypowy wynik? Podziel się nim na naszym [Discordzie Zmodyfikowani](https://discord.gg/9Y6akmdsM) lub zostaw zgłoszenie w zakładce [GitHub Issues](https://github.com/modyfikatorcasper/modilab-qa-ps3/issues). Podaj model konsoli, firmware, wersję aplikacji i wynik testu, żebyśmy mogli sprawdzić, co się stało. Przed udostępnieniem raportu ukryj numery seryjne i dane osobowe.

Do zgłoszenia dołącz kroki odtworzenia błędu. Nie udostępniaj zrzutów pamięci flash ani prywatnych identyfikatorów.

**Modyfikator i zespół**
