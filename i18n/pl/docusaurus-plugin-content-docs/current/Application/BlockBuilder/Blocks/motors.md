---
id: Motors
title: Silniki
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# Silniki

Bloki silników uruchamiają, zatrzymują i ustawiają w pozycji silniki podłączone do portów huba oraz dostrajają ich ruch. Kategoria pojawia się, gdy hub w profilu ma porty silników. W każdym bloku wybierasz hub i jeden lub więcej portów.

Niektóre bloki wymagają silnika z wbudowanym czujnikiem obrotu (enkoderem), takiego jak silniki kątowe Technic, oraz huba, który potrafi nim sterować. Takie bloki oznaczono jako „silniki z enkoderem”. Nie są dostępne dla hubów SBrick, SBrick Plus, BuWizz 2, WeDo 2.0 i Mould King. Technic Move Hub też działa z tymi blokami (jego silniki to porty `A`, `B` i `C`), a do tego ma własne bloki profilu samochodu: zobacz [Technic Move Hub](#technic-move-hub) na końcu tej strony.

## Uruchamianie silników {#running-motors}

:::info Domyślna prędkość: 75 %
Każdy port ma prędkość, której używają bloki bez własnego pola prędkości (**uruchom silnik**, **uruchom … przez**, **iść … do pozycji**). Wynosi ona **75 %**, dopóki blok **ustaw prędkość na** jej nie zmieni, tak jak w aplikacjach LEGO® SPIKE™ i Robot Inventor. Blok **zatrzymaj silnik** jej nie resetuje: po `ustaw prędkość na 60` → `uruchom silnik` → `zatrzymaj silnik` kolejny blok **uruchom silnik** znów działa z prędkością 60 %. Pola prędkości w blokach też mają wartość 75, gdy przeciągasz bloki do programu.

Dotyczy to każdego huba, którym steruje MOCPilot: BuWizz 2, BuWizz 3, huby LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub), WeDo 2.0, SPIKE / Robot Inventor, SBrick i Mould King 4.0 / 6.0. Programy, które hub Robot Inventor lub SPIKE wykonuje samodzielnie ze slotu programu, też używają 75 %.
:::

:::info Domyślne zatrzymanie: hamulec
Dopóki blok **ustaw silnik na … przy zatrzymaniu** tego nie zmieni, silnik zatrzymuje się w trybie **hamulec**, tak jak w aplikacjach LEGO® SPIKE™ i Robot Inventor: na końcu bloków **uruchom … przez** i **iść … do pozycji** oraz po bloku **zatrzymaj silnik**. Dotyczy to silników z enkoderem na hubach LEGO Powered Up, hubów Robot Inventor i SPIKE oraz SBrick. Proste silniki bez enkodera, na przykład silniki pociągów, zatrzymują się tak jak wcześniej. Tryb **utrzymaj pozycję** lub **toczenie** wybierzesz blokiem **ustaw silnik na … przy zatrzymaniu**.

Na hubach LEGO Powered Up (Technic Hub, City Hub, BOOST Move Hub) bloki silników czekają, aż hub zgłosi zakończenie ruchu, tak jak na hubie Robot Inventor, dzięki czemu następny blok nie ucina końca ruchu.
:::

### `ustaw prędkość na …` (Zaawansowany) {#block_hubs_all_motors_port_set_motor_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_set_motor_speed.svg" />
Ustawia prędkość (od −100 do 100 %), z jaką na tych portach działają bloki **uruchom silnik** i **uruchom … przez**. Sam blok nie uruchamia silnika. Bez niego prędkość wynosi 75 %, a zatrzymanie jej nie resetuje.

### `uruchom silnik …` (Początkujący) {#block_hubs_all_motors_port_start_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor.svg')} alt="block_hubs_all_motors_port_start_motor.svg" />
Uruchamia silnik w wybranym kierunku z prędkością ustawioną blokiem **ustaw prędkość na** (75 %, jeśli jej nie ustawiono).

- Kierunek: zgodnie z ruchem wskazówek zegara lub przeciwnie

### `uruchom silnik na … % prędkość` (Początkujący) {#block_hubs_all_motors_port_start_motor_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_start_motor_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_start_motor_at_speed.svg" />
Uruchamia silnik z podaną prędkością, od −100 do 100 %. Ujemna prędkość obraca go w drugą stronę.

- Typowe zastosowanie: jazda sterowana joystickiem lub suwakiem: wstaw wartość kontrolera do pola prędkości.

### `zatrzymaj silnik` (Początkujący) {#block_hubs_all_motors_port_stop_motor}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_stop_motor.svg')} alt="block_hubs_all_motors_port_stop_motor.svg" />
Zatrzymuje silnik. Prędkość ustawiona blokiem **ustaw prędkość na** zostaje: kolejny blok **uruchom silnik** znów działa z tą prędkością.

### `uruchom … przez …` (Zaawansowany) {#block_hubs_all_motors_port_run_for}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for.svg')} alt="block_hubs_all_motors_port_run_for.svg" />
Obraca silnik w wybranym kierunku przez podaną liczbę obrotów, stopni lub sekund.

- Kierunek: zgodnie z ruchem wskazówek zegara lub przeciwnie
- Jednostki: `obroty`, `stopnie`, `sekundy`
- Tylko silniki z enkoderem.

### `uruchom na … w … % prędkość` (Zaawansowany) {#block_hubs_all_motors_port_run_for_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_run_for_at_speed.svg?v=20261128')} alt="block_hubs_all_motors_port_run_for_at_speed.svg" />
Obraca silnik przez podaną liczbę obrotów, stopni lub sekund z podaną prędkością.

- Jednostki: `obroty`, `stopnie`, `sekundy`
- Tylko silniki z enkoderem.

## Pozycja {#position}

### `iść … do pozycji …` (Zaawansowany) {#block_hubs_all_motors_port_go_to_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_position.svg')} alt="block_hubs_all_motors_port_go_to_position.svg" />
Obraca silnik do pozycji absolutnej (własnego znacznika zera silnika).

- Droga: `najkrótsza droga`, `zgodnie z ruchem wskazówek zegara`, `przeciwnie do ruchu wskazówek zegara`
- Tylko silniki z enkoderem.

### `przejdź do względnej pozycji … w … % prędkość` (Początkujący) {#block_hubs_all_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_go_to_relative_position.svg?v=20261128')} alt="block_hubs_all_motors_port_go_to_relative_position.svg" />
Obraca silnik do pozycji podanej w stopniach, liczonej od punktu ustawionego blokiem **ustaw pozycję względną**.

- Typowe zastosowanie: skręcanie serwem, gdy wartość joysticka określa kąt.
- Tylko silniki z enkoderem; w BuWizz 3 użyj bloku poniżej.

### `przejdź do względnej pozycji …` (BuWizz 3) (Początkujący) {#block_hubs_buwizz3_motors_port_go_to_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_buwizz3_motors_port_go_to_relative_position.svg')} alt="block_hubs_buwizz3_motors_port_go_to_relative_position.svg" />
Wersja powyższego bloku dla BuWizz 3, bez pola prędkości.

- Huby: BuWizz 3 z silnikami z enkoderem.

### `ustaw pozycję względną …` (Początkujący) {#block_hubs_all_motors_port_set_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_relative_position.svg')} alt="block_hubs_all_motors_port_set_relative_position.svg" />
Przyjmuje, że bieżąca pozycja silnika ma podaną wartość. Od niej liczone są pozycje względne.

- Tylko silniki z enkoderem.

### `skalibruj zębatkę … środek … stopnie …` (Początkujący) {#block_hubs_all_motors_port_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_calibrate_steering_rack.svg')} alt="block_hubs_all_motors_port_calibrate_steering_rack.svg" />
Wyznacza środek i zakres ruchu zębatki układu kierowniczego.

- Silnik przesuwa zębatkę do obu końców, mierzy, jak daleko może się przesunąć, i zapisuje wynik w dwóch zmiennych wstawionych do pól: pozycję środka i zakres w stopniach (od środka do jednego końca). Zębatka zatrzymuje się na środku i ten punkt staje się pozycją względną 0: skręcaj blokiem **przejdź do względnej pozycji** `zakres × joystick / 100`.
- Układ kierowniczy musi mieć twarde mechaniczne ograniczniki po obu stronach (koniec zębatki lub przekładni).
- Tylko silniki z enkoderem.

## Ustawienia silnika {#motor-settings}

### `ustaw silnik na … przy zatrzymaniu` (Guru) {#block_hubs_all_motors_port_set_motor_to_at_stop}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motor_to_at_stop.svg')} alt="block_hubs_all_motors_port_set_motor_to_at_stop.svg" />
Określa, co robi silnik, gdy się zatrzymuje.

- `hamulec`: zatrzymuje się szybko. To ustawienie domyślne, dopóki ten blok go nie zmieni.
- `utrzymaj pozycję`: aktywnie utrzymuje swoją pozycję (przydatne przy skręcaniu).
- `toczenie`: swobodnie wytraca prędkość.
- Tylko silniki z enkoderem.

### `włącz wykrywanie zablokowania …` (Guru) {#block_hubs_all_motors_port_set_motors_stall_detection}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_motors_stall_detection.svg')} alt="block_hubs_all_motors_port_set_motors_stall_detection.svg" />
Włącza lub wyłącza wykrywanie zablokowania. Gdy jest włączone, zablokowany silnik się poddaje, zamiast dalej napierać, więc blok czekający na silnik może się zakończyć.

- Huby: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blok ma ikonę huba).

### `ustaw przyspieszenie na …` (Guru) {#block_hubs_all_motors_port_set_acceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_acceleration.svg')} alt="block_hubs_all_motors_port_set_acceleration.svg" />
Określa, jak szybko silnik przyspiesza.

- Opcje: `domyślny`, `szybki`, `zrównoważony`, `gładki`, `wolny`, `bardzo wolny`
- Tylko silniki z enkoderem.

### `ustaw spowolnienie na …` (Guru) {#block_hubs_all_motors_port_set_deceleration}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_set_deceleration.svg')} alt="block_hubs_all_motors_port_set_deceleration.svg" />
Określa, jak szybko silnik zwalnia.

- Opcje: `domyślny`, `szybki`, `zrównoważony`, `gładki`, `wolny`, `bardzo wolny`
- Tylko silniki z enkoderem.

## Wartości silnika {#motor-values}

### `pozycja` (Początkujący) {#block_hubs_all_motors_port_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_position.svg')} alt="block_hubs_all_motors_port_position.svg" />
Zwraca pozycję absolutną silnika.

- Tylko silniki z enkoderem.

### `pozycja względna` (Początkujący) {#block_hubs_all_motors_port_relative_position}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_relative_position.svg')} alt="block_hubs_all_motors_port_relative_position.svg" />
Zwraca pozycję względną silnika w stopniach.

- Tylko silniki z enkoderem.

### `prędkość` (Początkujący) {#block_hubs_all_motors_port_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_speed.svg')} alt="block_hubs_all_motors_port_speed.svg" />
Zwraca bieżącą prędkość silnika.

- Z silnikiem z enkoderem (w Technic Hub, City Hub, BOOST Move Hub, Technic Move Hub, SPIKE / Robot Inventor, na portach 1–4 BuWizz 3) blok zwraca zmierzoną prędkość.
- Huby bez czujnika prędkości (BuWizz 2, porty 5–6 BuWizz 3, WeDo 2.0, SBrick, Mould King) zwracają prędkość, z jaką działa port: prędkość po uruchomieniu i 0 po zatrzymaniu. Sam blok **ustaw prędkość na** nie zmienia jej aż do następnego uruchomienia (w SBrick działający port od razu przyjmuje nową prędkość).

### `moc` (Zaawansowany) {#block_hubs_all_motors_port_power}
<img src={useBaseUrl('/img/blocks/block_hubs_all_motors_port_power.svg')} alt="block_hubs_all_motors_port_power.svg" />
Zwraca bieżącą moc silnika.

- Huby: [MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub) (blok ma ikonę huba).

## Robot Inventor {#robot-inventor-motors}

Te bloki pochodzą z aplikacji Robot Inventor i działają tylko z [hubami MINDSTORMS Robot Inventor i SPIKE Prime](/docs/Application/Hubs/RobotInventorHub). Mają ikonę huba. Do sterowania robotem z dwoma kołami służą bloki [Ruch](/docs/Application/BlockBuilder/Blocks/Movement).

### `uruchom silnik na … % mocy` (Zaawansowany) {#block_ri_motor_start_power}
<img src={useBaseUrl('/img/blocks/block_ri_motor_start_power.svg')} alt="block_ri_motor_start_power.svg" />
Uruchamia silniki na wybranych portach z podaną mocą, od −100 do 100 % (domyślnie 75 %). W odróżnieniu od **uruchom silnik na … % prędkość** silnik nie utrzymuje regulowanej prędkości: pod obciążeniem zwalnia, jak silnik bez enkodera.

### `czy silnik został przerwany?` (Guru) {#block_ri_motor_was_interrupted}
<img src={useBaseUrl('/img/blocks/block_ri_motor_was_interrupted.svg')} alt="block_ri_motor_was_interrupted.svg" />
`true`, jeśli ostatnie polecenie silnika na tym porcie się nie skończyło, bo przerwał je inny blok silnika na tym samym porcie.

## Technic Move Hub {#technic-move-hub}

Technic Move Hub (w zdalnie sterowanych samochodach LEGO® Technic) można programować na dwa sposoby:

- **Bloki portów** (powyższe bloki silników). Trzy wbudowane silniki huba to porty: `A` i `B` to silniki napędowe, `C` to silnik układu kierowniczego. To silniki z enkoderem, więc działają na nich wszystkie powyższe bloki silników z wyjątkiem **włącz wykrywanie zablokowania** i **moc**. W modelach samochodów LEGO `A` przy jeździe do przodu obraca się w przeciwną stronę niż `B`, a układ kierowniczy na `C` ma ograniczniki: raz uruchom **skalibruj zębatkę** na `C`, a potem skręcaj blokiem **przejdź do względnej pozycji** na `C` (0 to środek). Sześć świateł huba to porty `1`–`6` [bloków światła](/docs/Application/BlockBuilder/Blocks/Light), a bloki [nachylenia, przyspieszenia i orientacji](/docs/Application/BlockBuilder/Blocks/Sensors#hub-tilt-and-orientation) działają tak jak w Technic Hub.
- **Bloki profilu samochodu** (poniżej): jazda, skręt, hamulec, impuls mocy, światła i tryb zasilania, przez konfigurację samochodu wgraną do huba. Zobacz [Konfiguracje Technic Move Hub](/docs/Application/Hubs/TechnicMoveHubConfigurations).

:::caution Jeden sposób na hub
Bloki profilu i bloki portów sterują tymi samymi silnikami i światłami: wygrywa ostatnie polecenie, a blok profilu odbiera silniki i światła z powrotem. Sprawdzanie programu w edytorze bloków ostrzega o tym na każdym bloku portu tego huba: „… jest sterowany zarówno blokami profilu samochodu, jak i blokami portów”.
:::

### `uruchom silniki przy … % prędkość` (Początkujący) {#block_hubs_technicmove_motors_start_motors_at_speed}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_start_motors_at_speed.svg?v=20261128')} alt="block_hubs_technicmove_motors_start_motors_at_speed.svg" />
Uruchamia silniki napędu z podaną prędkością.

### `impuls mocy` (Początkujący) {#block_hubs_technicmove_motors_power_pulse}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_power_pulse.svg')} alt="block_hubs_technicmove_motors_power_pulse.svg" />
Wysyła impuls mocy do silników napędu.

- Typowe zastosowanie: krótkie przyspieszenie przed kolejnymi blokami.

### `zatrzymaj silniki` (Początkujący) {#block_hubs_technicmove_motors_stop_motors}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_stop_motors.svg')} alt="block_hubs_technicmove_motors_stop_motors.svg" />
Zatrzymuje silniki napędu.

### `ustaw hamulec silnika …` (Początkujący) {#block_hubs_technicmove_motors_brake}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_brake.svg')} alt="block_hubs_technicmove_motors_brake.svg" />
Włącza lub wyłącza hamulec silników napędu.

- Opcje: `wyłącz`, `włączone`

### `ustaw drążek kierowniczy na …` (Początkujący) {#block_hubs_technicmove_motors_set_steering_rack_to}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_set_steering_rack_to.svg')} alt="block_hubs_technicmove_motors_set_steering_rack_to.svg" />
Ustawia układ kierowniczy w podanej pozycji.

### `kalibruj drążek kierowniczy` (Początkujący) {#block_hubs_technicmove_motors_calibrate_steering_rack}
<img src={useBaseUrl('/img/blocks/block_hubs_technicmove_motors_calibrate_steering_rack.svg')} alt="block_hubs_technicmove_motors_calibrate_steering_rack.svg" />
Kalibruje układ kierowniczy własnym algorytmem huba, który automatycznie wyznacza zakres skrętu.

- Układ kierowniczy musi mieć twarde mechaniczne ograniczniki (na przykład końce zębatki).
