# ModiLab QA PS3 · 1.0.0-beta.1

First public beta of our PS3 diagnostic application / Pierwsza publiczna beta naszej aplikacji diagnostycznej PS3.

**In-app version / Wersja w aplikacji:** 1.0.0-beta.1 · **XMB:** 03.27 · **Title ID:** THERMAL01

## Tested configurations / Przetestowane konfiguracje

Our hardware tests / Nasze testy na rzeczywistym sprzęcie:
- CECHA, CECHC, CECHJ, CECHL, CECH-2004B, CECH-2504, CECH-3000 (including Japanese units / również japońskie).
- Firmware 4.93; HEN, HEN + FrameShift, CFW Evilnat, qCFW.
- The application runs on these tested setups. Not every module is supported in every environment. / Aplikacja działała w wymienionych konfiguracjach. Nie każda funkcja jest dostępna w każdym środowisku.

**Clock control / Regulacja zegarów RSX:** standard HEN without active LV1 access does not support RSX clock adjustment. HEN + FrameShift with LV1 active was tested with this feature. / Zwykły HEN bez aktywnego dostępu LV1 nie obsługuje zmiany zegarów RSX. Funkcję sprawdziliśmy w środowisku HEN + FrameShift z aktywnym LV1.

## Known issues / Znane problemy

### English

- **Max Load:** screen flickering and uneven screensaver animation may occur during heavy workload. Cause under investigation.
- **Drive / SMART:** occasionally the first attempt does not show results. If necessary, refresh the reading manually.
- **PS2 test display:** on some emulation configurations the test image may appear duplicated or incorrectly rendered. This depends on the emulator in use; a fix is planned for a future update.

PS1 and PS2 tests are available on supported full CFW configurations with Cobra; these two tests are not supported under HEN or qCFW in this beta. Without webMAN MOD, select and start the supplied PS2 test disc manually from XMB. After the test, follow the on-screen exit instructions and reopen QA Lab manually to continue. The application does not return automatically.

### Polski

- **Max Load:** przy dużym obciążeniu może wystąpić migotanie obrazu i nierówny ruch wygaszacza. Przyczyna jest badana.
- **Dysk / SMART:** sporadycznie wynik nie pojawia się przy pierwszym wejściu. W razie potrzeby odśwież odczyt ręcznie.
- **Obraz testu PS2:** zależnie od emulatora obraz może być zdublowany lub wyświetlany nieprawidłowo. Poprawkę planujemy w kolejnej aktualizacji.

Testy PS1 i PS2 wymagają obsługiwanej konfiguracji pełnego CFW z Cobrą; w tej becie te dwie próby nie są dostępne pod HEN ani qCFW. Bez webMAN MOD uruchom dostarczoną płytę testową PS2 ręcznie z XMB. Po teście postępuj zgodnie z instrukcją na ekranie, zakończ próbę i ponownie uruchom QA Lab, aby kontynuować diagnostykę. Aplikacja nie otwiera się automatycznie.

## Release package / Paczka wydaniowa

`ModiLab-QA-PS3-1.0.0-beta.1.pkg`

SHA-256: `200e10cecc7d62541dcbb16fbbb1e39d236e950e4999e948ba2fa986e5ee8bd7`

## Feedback / Zgłaszanie błędów

Include app version, CECH model, firmware, environment, test, result and steps to reproduce. Hide serial numbers and personal data. Do not attach flash dumps.

Podaj wersję aplikacji, model CECH, firmware, środowisko, test, wynik i kroki do odtworzenia. Ukryj numery seryjne i dane osobowe. Nie załączaj zrzutów flash.
