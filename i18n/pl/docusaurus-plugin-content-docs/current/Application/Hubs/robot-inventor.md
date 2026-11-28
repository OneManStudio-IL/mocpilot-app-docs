---
id: RobotInventorHub
title: Hub MINDSTORMS Robot Inventor
description: "Podłącz hub LEGO MINDSTORMS Robot Inventor (51515) lub SPIKE Prime przez Bluetooth albo USB, także z firmware SPIKE App 3, korzystaj z jego bloków i przywróć hub, jeśli przestanie działać."
---

import Screenshot from '@site/src/components/Screenshot';

# Hub MINDSTORMS Robot Inventor

Hubem zestawu LEGO® MINDSTORMS® Robot Inventor (51515) jest **LEGO® Technic™ Large Hub** (88016): sześć portów A–F, matryca świetlna 5×5, głośnik, żyroskop i akcelerometr. MOCPilot steruje nim tymi samymi blokami co aplikacja Robot Inventor, a do tego daje wszystko, co dodaje sam MOCPilot: panel, gamepad i pozostałe huby profilu.

**Hub SPIKE™ Prime** (45601) to ten sam sprzęt z firmware LEGO® Education. MOCPilot obsługuje oba firmware SPIKE: obecne firmware **SPIKE App 3**, przez Bluetooth Low Energy na każdym urządzeniu, także na iPhonie i iPadzie (zobacz [Firmware SPIKE App 3](#spike-app-3)), oraz starsze firmware **SPIKE Legacy**. Zobacz [Firmware](#firmware).

## Co potrafi {#features}

- **Bloki logiczne**: wszystkie bloki aplikacji Robot Inventor, zobacz [Bloki Robot Inventor](#blocks).
- **Szybkie połączenia**: silniki, czujniki, [matryca świetlna](/docs/Application/Links/Blocks/OutputBlocks#hub-matrix) i [światła czujnika odległości](/docs/Application/Links/Blocks/OutputBlocks#op-sensorlights).
- **Monitor huba**: bateria, orientacja, nachylenie i urządzenia na portach, zobacz [Monitor huba](/docs/Application/Hubs/ConnectingHubs#hub-monitor).

Program z bloków może działać na dwa sposoby: przez **streaming**, gdy MOCPilot wykonuje program i wysyła polecenia do huba (urządzenie musi pozostać połączone), albo przez **pobieranie**, gdy MOCPilot zapisuje program w jednym ze slotów programów huba, a hub wykonuje go samodzielnie. Zobacz [Uruchamianie programu na hubie](#download).

## Podłączanie huba {#connect}

Dodaj hub jak zwykle ([Dodawanie i łączenie huba](/docs/Application/Hubs/ConnectingHubs)) i wybierz **Lego® Large Hub** (lub **LEGO® SPIKE™ Prime Hub** dla firmware SPIKE Legacy; w przypadku firmware SPIKE App 3 zobacz [Firmware SPIKE App 3](#spike-app-3)). Na komputerze strona łączenia ma u góry przełącznik **Bluetooth / USB**. MOCPilot zapamiętuje Twój wybór dla tego modelu huba.

### Przez Bluetooth {#bluetooth}

Hub korzysta z klasycznego Bluetooth, a nie z Bluetooth Low Energy: działa na Androidzie, Macu i Windows, ale nie na iPhonie i iPadzie.

1. Włącz hub.
2. Sparuj go w ustawieniach Bluetooth urządzenia jak zwykłe urządzenie Bluetooth (w Windows: **Ustawienia → Bluetooth i urządzenia → Dodaj urządzenie**). Naciśnij przycisk Bluetooth na hubie, żeby można go było znaleźć.
3. W MOCPilot dotknij **Skanuj**.

### Kablem USB {#usb}

W Windows i na Macu możesz też podłączyć hub jego kablem USB. Nie trzeba instalować żadnego sterownika LEGO.

1. Podłącz hub do komputera kablem USB i włącz hub.
2. Dotknij **Połącz**.

Jeśli MOCPilot pokazuje **Brak huba na USB**, sprawdź kabel (niektóre kable tylko ładują) i czy hub jest włączony.

<Screenshot name="robot-inventor-connect" alt="Podłączanie huba Robot Inventor: przełącznik Bluetooth / USB" width={900} />

### Najpierw zamknij aplikację LEGO {#close-lego-app}

Hub przyjmuje tylko jedno połączenie. Jeśli otwarta jest aplikacja MINDSTORMS lub SPIKE i trzyma hub, MOCPilot pokazuje **Hub jest zajęty: używa go inna aplikacja (LEGO MINDSTORMS lub SPIKE). Zamknij tę aplikację i spróbuj ponownie.** Zamknij aplikację LEGO i połącz się ponownie.

## Bloki Robot Inventor {#blocks}

Gdy profil ma hub Robot Inventor lub SPIKE Prime, paleta Bloków logicznych dostaje bloki aplikacji Robot Inventor. Bloki, które może wykonać tylko ten hub, mają czarno-białą **ikonę huba**.

| Kategoria | Bloki Robot Inventor |
|---|---|
| [Ruch](/docs/Application/BlockBuilder/Blocks/Movement) (nowa kategoria) | silniki ruchu, prędkość, droga na obrót, jazda, skręt, sterowanie jak w czołgu, przyspieszenie, zatrzymanie, „czy ruch został przerwany?” |
| [Silniki](/docs/Application/BlockBuilder/Blocks/Motors#robot-inventor-motors) | uruchamianie z mocą, „czy silnik został przerwany?”, a także moc silnika i wykrywanie zablokowania |
| [Światło](/docs/Application/BlockBuilder/Blocks/Light#robot-inventor-light) | obraz na kilka sekund, animacje z edytorem klatek, jasność pikseli, a także światła czujnika odległości |
| [Dźwięki](/docs/Application/BlockBuilder/Blocks/Sounds#robot-inventor-sounds) | sygnały, dźwięki robota zapisane w hubie, głośność, efekty dźwiękowe, muzyka: nuty, bębny, pauzy, instrument, tempo |
| [Czujniki](/docs/Application/BlockBuilder/Blocks/Sensors#robot-inventor-sensors) | czujnik siły, gesty, orientacja, kąty odchylenia / pochylenia / przechylenia, zerowanie odchylenia, prędkość kątowa, przyspieszenie, przechylenie w danym kierunku, radio między hubami |
| [Wydarzenia](/docs/Application/BlockBuilder/Blocks/Events#robot-inventor-events) | gdy hub zostanie potrząśnięty lub stuknięty, leży na boku, jest przechylony, gdy czujnik siły zostanie naciśnięty, gdy przyjdzie sygnał radiowy |

Bloki kontroli, operatorów, zmiennych, list i Moich bloków z aplikacji Robot Inventor są takie same jak [podstawowe bloki](/docs/Application/BlockBuilder/Blocks/BlocksIntroducing) MOCPilot. Bloki, które obejmują już ogólne bloki hubów (prędkość i pozycja silnika, czujniki koloru i odległości, matryca świetlna, przycisk huba, stoper), są w swoich zwykłych kategoriach.

Hub SPIKE Prime nie ma dźwięków robota ani innych plików dźwiękowych, ani radia między hubami, dlatego bloki **zagraj dźwięk** i **uruchom dźwięk** oraz bloki radia są tylko dla firmware Robot Inventor. Z firmware SPIKE Legacy oba [silniki ruchu](/docs/Application/BlockBuilder/Blocks/Movement) muszą być tego samego typu.

## Uruchamianie programu na hubie {#download}

Podobnie jak aplikacja Robot Inventor, MOCPilot może zapisać program z Bloków logicznych w jednym z 20 slotów programów huba (0–19). Hub wykonuje go wtedy bez aplikacji: możesz odłączyć telefon lub komputer, a później ponownie uruchomić program przyciskami samego huba.

### Przycisk i karta slotu {#slot-card}

Gdy hub Robot Inventor lub SPIKE Prime jest połączony z profilem Bloków logicznych, w prawym dolnym rogu edytora, obok powiększenia, pojawia się przycisk. Pokazuje numer wybranego slotu na małej matrycy 5×5 albo znak streamingu. Dotknij go, aby otworzyć kartę:

- hub z wybranym slotem; **‹** i **›** wybierają slot 0–19;
- **Pobieranie / Streaming**: jak działa **Uruchom** dla tego huba;
- przycisk **pobierania** (⤓): zapisuje program w slocie bez uruchamiania go;
- wiersz stanu: postęp, *Slot 3: program jest na hubie* albo informacja, co poszło nie tak.

Gdy połączonych jest kilka hubów Robot Inventor lub SPIKE Prime, karta ma też przycisk huba: dotknij go, aby wybrać, który hub dostanie program. MOCPilot zapamiętuje tryb i slot na tym urządzeniu.

<Screenshot name="robot-inventor-slot-card" alt="Karta slotu: hub, strzałki slotu, przełącznik Pobieranie / Streaming i przycisk pobierania" width={500} />

### Pobieranie {#download-mode}

W trybie **Pobieranie** przycisk **Uruchom** zamienia program z bloków w program huba, zapisuje go w wybranym slocie i uruchamia na hubie. Zapis trwa kilka sekund; potem program działa na hubie samodzielnie.

- Aby później uruchomić go ponownie bez aplikacji, wybierz slot lewym i prawym przyciskiem huba i naciśnij środkowy przycisk.
- **Środkowy przycisk** huba zatrzymuje program.
- Aby wrócić do uruchamiania programów z MOCPilot, przełącz kartę na **Streaming**.

### Co może działać na hubie {#download-blocks}

Większość bloków może trafić na hub:

- wydarzenia: start programu, wiadomości, warunki, stoper, przyciski huba, czujniki, gesty, orientacja, przechylenie i sygnały radiowe;
- kontrola, operatory, zmienne, listy i Moje bloki;
- wszystkie bloki Robot Inventor oraz bloki silników, światła i czujników tego huba.

Niektóre bloki potrzebują aplikacji i nie mogą działać na samym hubie: bloki panelu i gamepada, bloki innych hubów, wydarzenie **środkowego przycisku** (na hubie ten przycisk zatrzymuje program), wydarzenia baterii i połączenia, temperatura oraz kalibracja listwy zębatej. Jeśli program zawiera którykolwiek z nich, nic nie zostaje zapisane: karta pokazuje **Te bloki nie mogą działać na hubie bez aplikacji** i wymienia je. Usuń te bloki albo użyj trybu **Streaming**.

Jeśli zapis się nie powiedzie, wiersz stanu podaje przyczynę, na przykład **Za mało miejsca na hubie** albo **Hub nie odpowiedział**. Spróbuj ponownie albo uruchom hub ponownie, jeśli błąd się powtarza.

## Firmware SPIKE App 3 {#spike-app-3}

SPIKE App 3 to firmware, które instaluje obecna aplikacja LEGO® Education SPIKE™. MOCPilot obsługuje je jako osobny typ huba, **LEGO® SPIKE™ Prime Hub (SPIKE App 3)**: hub SPIKE Prime (45601), a także hub Robot Inventor (51515), gdy aplikacja SPIKE wgra na niego to firmware.

- **Połączenie**: Bluetooth Low Energy na każdym urządzeniu, także na iPhonie i iPadzie. Nie parujesz huba w ustawieniach Bluetooth: włącz go i dotknij **Skanuj** w MOCPilot. To firmware nie łączy się kablem USB.
- **Slot streamingu.** Firmware nie ma własnego trybu streamingu, dlatego MOCPilot zapisuje mały program odbiornika w jednym ze slotów programów huba (0–19) i go uruchamia. Gdy dodajesz hub, MOCPilot pyta, którego slotu użyć (proponuje 19). Zawartość tego slotu zostaje usunięta. Slot możesz później zmienić na [karcie slotu](#slot-card) w edytorze (**Streaming**): odbiornik przenosi się do nowego slotu.
- **Pobieranie** działa tak, jak opisano w [Uruchamianie programu na hubie](#download): wybierz slot strzałkami (nie slot streamingu) i dotknij **Uruchom** albo przycisku pobierania, aby zapisać program bez uruchamiania go. Program zostaje na hubie. Hub potrzebuje około 2 sekund, aby uruchomić pobrany program. Przełączenie karty z powrotem na **Streaming** ponownie uruchamia odbiornik.
- **Przyciski huba.** Gdy hub jest połączony, możesz uruchamiać programy z jego slotów jego własnymi przyciskami. MOCPilot utrzymuje połączenie i przejmuje hub z powrotem (ponownie uruchamia odbiornik), gdy dotkniesz **Uruchom** w trybie **Streaming**. Środkowy przycisk należy do firmware: zatrzymuje działający program.
- **Bloki**: ogólne bloki silników i moc silnika, ruch (pary silników), matryca świetlna 5×5 (obrazy, animacje, tekst, piksele, orientacja), sygnały i nuty, głośność, czujniki koloru, odległości i siły, światła czujnika odległości, lewy i prawy przycisk huba, gesty, orientacja, nachylenie, przyspieszenie, żyroskop, bateria i światło środkowego przycisku, a także pozostałe [bloki Robot Inventor](#blocks) poza wymienionymi niżej. Szybkie połączenia i monitor huba działają tak jak z hubem Robot Inventor.
- **Niedostępne** z tym firmware: dźwięki robota i inne pliki dźwiękowe aplikacji Robot Inventor, radio między hubami, wykrywanie zablokowania silnika i zmiana nazwy huba.

## Firmware {#firmware}

MOCPilot działa z własnym firmware LEGO huba i go nie zastępuje:

- **Hub Robot Inventor**: firmware aplikacji MINDSTORMS Robot Inventor. Ostatnia wersja to firmware 1.5.6 z oprogramowaniem huba 3.2.36.
- **Hub SPIKE Prime**: firmware **SPIKE App 3** z obecnej aplikacji SPIKE (dodaj hub jako **LEGO® SPIKE™ Prime Hub (SPIKE App 3)**, zobacz [Firmware SPIKE App 3](#spike-app-3)) albo starsze firmware **SPIKE Legacy** z aplikacji SPIKE 2 (dodaj go jako **LEGO® SPIKE™ Prime Hub**). Hub Robot Inventor z firmware SPIKE App 3 również dodaje się jako **LEGO® SPIKE™ Prime Hub (SPIKE App 3)**.

Gdy hub jest gotowy, pokazuje na matrycy świetlnej numer slotu programu.

## Jeśli hub się nie uruchamia {#restore}

Jeśli hub się nie uruchamia, pozostaje ciemny albo nie pokazuje numeru slotu, najpierw przywróć go oficjalną aplikacją. Te same kroki przywracają hub z firmware SPIKE App 3 do firmware Robot Inventor lub SPIKE Legacy:

1. Otwórz aplikację MINDSTORMS Robot Inventor (dla huba SPIKE Prime aplikację SPIKE Legacy) i podłącz hub kablem USB.
2. Uruchom aktualizację huba (**Update hub firmware**). Zapisuje ona od nowa firmware, oprogramowanie huba i dźwięki robota i trwa około 6 minut. Nie odłączaj huba, dopóki trwa.
3. Zamknij aplikację LEGO i połącz hub w MOCPilot.

### Tryb odzyskiwania (DFU) {#dfu}

Tylko jeśli oficjalna aplikacja w ogóle nie widzi huba, możesz zapisać firmware przez tryb odzyskiwania huba (DFU). To opcja dla doświadczonych użytkowników:

1. Wyłącz hub i odłącz go. Przytrzymaj **przycisk Bluetooth** i podłącz kabel USB; trzymaj, aż światło przycisku zacznie migać na czerwono, zielono i niebiesko. Komputer widzi teraz „LEGO Technic Large Hub in DFU Mode”.
2. W Windows zainstaluj jednorazowo sterownik WinUSB dla tego urządzenia, na przykład programem Zadig. Mac i Linux nie potrzebują sterownika.
3. Zapisz obraz firmware aplikacji Robot Inventor (1.5.6) narzędziem `dfu-util` pod adresem `0x08008000`. Po zakończeniu hub sam się uruchomi ponownie. Nie odłączaj go podczas zapisu.
4. Następnie uruchom **Update hub firmware** w aplikacji Robot Inventor (zobacz wyżej), aby przywrócić oprogramowanie huba i dźwięki.

DFU zapisuje tylko firmware. Samego bootloadera odzyskiwania nie da się nadpisać, więc zawsze możesz spróbować ponownie.
