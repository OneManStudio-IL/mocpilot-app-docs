---
id: HubFunctions
title: Speciální funkce hubů
description: "Speciální funkce hubů Technic Move, BuWizz, SBrick, Mould King, Robot Inventor a dalších v obou editorech."
---

# Speciální funkce hubů {#hub-specific-functions}

Každý hub s porty umí ovládat motory a světla. Některé huby umí víc. V editoru **Rychlá propojení** se tyto funkce objeví v paletě, jen pokud je takový hub v profilu; v editoru **Logické bloky** jde o bloky určené pro konkrétní hub.

## Motory s enkodéry (LEGO® Technic, City, BOOST, Robot Inventor, BuWizz 3.0 Pro) {#motors-with-encoders-lego-technic-city-boost-robot-inventor-buwizz-30-pro}

| Funkce | Rychlá propojení | Logické bloky |
|---|---|---|
| Řízení rychlosti | [Motor](/docs/Application/Links/Blocks/OutputBlocks#op-motor) | nastavit rychlost na, spustit motor na … % rychlost |
| Servo řízení s kalibrací | [Servo](/docs/Application/Links/Blocks/OutputBlocks#op-servo) (Ručně / Auto) | jít na relativní polohu, kalibrovat ozubený hřeben |
| Otočení o úhel | [Otočit o stupně](/docs/Application/Links/Blocks/OutputBlocks#op-degrees) | běžet … po dobu |
| Absolutní poloha (úhlové motory) | [Jet do polohy](/docs/Application/Links/Blocks/OutputBlocks#op-goto) | jít … do polohy |
| Chování při zastavení: volnoběh, brzda, držení | Motor → **Při zastavení** | nastavit motor na … při zastavení |
| Předvolby zrychlení hubu | Motor → **Zrychlení hubu** | nastavit zrychlení na, nastavit zpomalení na |
| Rychlost, poloha, výkon a proud jako vstup | [Vstup Hub](/docs/Application/Links/Blocks/InputBlocks#src-hub) | rychlost, poloha, relativní poloha, výkon |

## Technic Move Hub {#technic-move-hub}

Hub dálkově ovládaných aut LEGO® Technic (Porsche GT4 e-Performance, Lamborghini Revuelto, Batmobile™ Tumbler).

- Pohon, řízení a světla se ovládají podle funkce, ne podle portu.
- **Řízení** si samo kalibruje hřeben řízení.
- **Brzda**, **Boost** (režim výkonu) a **Výkonový pulz** (jen s konfigurací Batmobile™ Tumbler).
- **Konfigurace hubu**: profil auta nahrajete do hubu přes **Moje huby → Vybrat konfiguraci**. Viz [Konfigurace Technic Move Hubu](/docs/Application/Hubs/TechnicMoveHubConfigurations).
- Logické bloky: bloky profilu auta (*spustit motory*, *nastavit řízení na*, *nastavit brzdu motorů*, *výkonový impuls*, *zapnout světla*, *nastavit režim napájení*), nebo běžné bloky pro porty: motory `A`, `B` (pohon) a `C` (řízení; *kalibrovat ozubený hřeben* na `C`, pak *jít na relativní polohu*), světla `1`–`6` jednotlivě, náklon, zrychlení a orientace. Na jednom hubu používejte jen jeden způsob: oba ovládají stejné motory a světla. Viz [Motory → Technic Move Hub](/docs/Application/BlockBuilder/Blocks/Motors#technic-move-hub).
- Rychlá propojení: **Ovládání** v bloku Hub volí **Profil auta** (řádky pohánějí, řídí a přepínají světla) nebo **Porty** (motory `A`, `B`, `C` a světla `1`–`6`, jako u ostatních hubů). Viz [Blok Hub a porty → Technic Move Hub](/docs/Application/Links/HubsAndPorts#technic-move-hub). [Vstup Hub](/docs/Application/Links/Blocks/InputBlocks#src-hub) umí číst i jeho náklon, zrychlení a rychlost otáčení.

## BuWizz 2.0 {#buwizz-20}

- **Režim výkonu**: Pomalé, Normální, Rychlé, Ludicrous. Rychlá propojení: operace [Režim výkonu](/docs/Application/Links/Blocks/OutputBlocks#op-powermode); Logické bloky: *nastavit … režim napájení na*.
- Aktuální režim výkonu, **Výstupní napětí** a proud motoru jako vstupy. Bez zátěže je výstupní napětí asi 6,3 V v režimu Pomalé, 7,7 V v režimu Normální, 9,15 V v režimu Rychlé a 10,5 V v režimu Ludicrous.
- Jednoduché řízení rychlosti na portech 1–4: bez řízení polohy.

## BuWizz 3.0 Pro {#buwizz-30-pro}

- LED **Barva portu** na portech 1–4: ze seznamu nebo jako RGB ([Barva portu](/docs/Application/Links/Blocks/OutputBlocks#op-portcolor); *nastavit barvu LED portu na*).
- Proud motoru jako vstup, relativní polohy.
- Motory se senzorem (Technic L a XL, SPIKE, Robot Inventor a šedé úhlové motory) na portech 1–4 běží s regulací rychlosti: hub drží nastavenou rychlost, takže se točí rovnoměrně i při nízké rychlosti (zhruba od 20 %). Při zastavení dojíždějí setrvačností. Jednoduché motory, světla a porty A a B fungují jako dřív.
- Motory BOOST (ze sady s BOOST Move Hub) na BuWizz 3.0 Pro nefungují: hub je rozpozná jen občas a motor se netočí správně.

## SBrick a SBrick Plus {#sbrick-and-sbrick-plus}

- Motory a světla s řízením rychlosti.
- Bez řízení polohy: Servo, Otočit o stupně a Jet do polohy nejsou k dispozici.
- Při zastavení motory dojíždějí volnoběhem; brzdu ani držení u SBricku zvolit nelze.
- Písmena portů A–D v MOCPilotu jsou ta, která jsou natištěna na hubu.
- Napětí baterie se zobrazuje ve voltech; procento baterie je přibližné (počítáno v rozsahu 4,8–9 V).
- Senzory na portech SBricku Plus (přes adaptéry) zatím nejsou podporovány.

## Mould King 4.0 a 6.0 {#mould-king-40-and-60}

- Jen příkazy: žádné senzory, žádná tlačítka, žádná zpětná vazba o připojení.
- **Řídicí kanál** A, B nebo C: operace [Kanál](/docs/Application/Links/Blocks/OutputBlocks#op-channel) v Rychlých propojeních, blok *nastavit … řídicí kanál na* v Logických blocích nebo **Vyberte kanál** v Mých hubech.
- Nejvýše 3 Mould King 4.0 nebo 1 Mould King 6.0 na profil a jen jeden typ Mould King na profil.

## Robot Inventor (LEGO® Large Hub) {#robot-inventor-lego-large-hub}

Vše o připojení, firmwaru a blocích: [Hub MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub).

- **LED matice**: ukazatel úrovně, číslo nebo obrázek v Rychlých propojeních; text a pixely v Logických blocích.
- **Světla senzoru vzdálenosti** („oči“ senzoru).
- **Detekce zablokování** a výkon motoru.
- Všechny bloky aplikace Robot Inventor: [Pohyb](/docs/Application/BlockBuilder/Blocks/Movement), zvuky a hudba hubu, gesta, stáčení, senzor síly, rádio mezi huby.
- Klasický Bluetooth (na iPhonu a iPadu není k dispozici) nebo kabel USB ve Windows a na Macu.

## Huby LEGO® s barevnou LED {#lego-hubs-with-a-colour-led}

Technic, City, BOOST, Technic Move, WeDo 2.0, Robot Inventor a ovladač: barvu LED hubu můžete nastavit ze seznamu nebo jako RGB (Rychlá propojení: [LED hubu](/docs/Application/Links/Blocks/OutputBlocks#hub-led), Logické bloky: *nastavit barvu LED na*).

## Ovladač LEGO® Powered Up Remote Control {#lego-powered-up-remote-control}

Jeho tlačítka jsou vstupy, takže model můžete přes MOCPilot řídit fyzickým ovladačem (Rychlá propojení: vstup **Hub** → Tlačítko; Logické bloky: události tlačítek hubu).

- Tlačítka: +, červené a − na straně A (vlevo) a na straně B (vpravo) a zelené tlačítko uprostřed. Logické bloky je nazývají `A +`, `A červené`, `A −`, `B +`, `B červené`, `B −` a `zelené`; Rychlá propojení je nazývají **Tlačítko A +**, **Tlačítko A červené**, **Tlačítko A −**, **Tlačítko B +**, **Tlačítko B červené**, **Tlačítko B −** a **Zelené tlačítko**.
- Každé tlačítko funguje samostatně, takže můžete držet několik najednou: například na jedné straně držet plyn a druhou zatáčet.
- Ovladač hlásí úroveň baterie v procentech a barvu jeho LED lze měnit (viz výše).

## Vestavěné senzory {#built-in-sensors}

Úroveň a napětí baterie, teplota desky, náklon (klopení, klonění, stáčení), zrychlení a orientace jsou k dispozici u hubů, které je mají. Nastavte **Orientace hubu** (Rychlá propojení) nebo *nastavit orientaci náklonu* (Logické bloky) podle toho, jak je hub namontovaný.

V Logických blocích hlásí huby Technic Hub, Technic Move Hub, Robot Inventor a SPIKE Prime také svou rychlost otáčení (gyroskop, *rychlost otáčení (°/s)*) a Technic Hub a BOOST Move Hub hlásí proud, který odebírají (*proud (mA)*). Viz [Senzory](/docs/Application/BlockBuilder/Blocks/Sensors#hub-state).
