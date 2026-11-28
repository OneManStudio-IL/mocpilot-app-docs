---
id: HubFunctions
title: Špecifické funkcie hubov
description: "Špeciálne funkcie hubov Technic Move, BuWizz, SBrick, Mould King, Robot Inventor a ďalších v oboch editoroch."
---

# Špecifické funkcie hubov {#hub-specific-functions}

Každý hub s portami dokáže ovládať motory a svetlá. Niektoré huby vedia viac. V **Rýchlych prepojeniach** sa tieto funkcie zobrazia v palete iba vtedy, keď je takýto hub v profile; v **Logických blokoch** sú to bloky špecifické pre daný hub.

## Motory s enkodérom (LEGO® Technic, City, BOOST, Robot Inventor, BuWizz 3.0 Pro) {#motors-with-encoders-lego-technic-city-boost-robot-inventor-buwizz-30-pro}

| Funkcia | Rýchle prepojenia | Logické bloky |
|---|---|---|
| Riadenie rýchlosti | [Motor](/docs/Application/Links/Blocks/OutputBlocks#op-motor) | Nastaviť rýchlosť motora, Spustiť motor rýchlosťou |
| Servo riadenia s kalibráciou | [Servo](/docs/Application/Links/Blocks/OutputBlocks#op-servo) (Ručne / Automaticky) | Ísť na relatívnu pozíciu, Kalibrovať riadiaci rám |
| Otočenie o uhol | [Otočiť o stupne](/docs/Application/Links/Blocks/OutputBlocks#op-degrees) | Spustiť na |
| Absolútna poloha (uhlové motory) | [Ísť do polohy](/docs/Application/Links/Blocks/OutputBlocks#op-goto) | Ísť do polohy |
| Správanie pri zastavení: dobeh, brzda, držanie | Motor → **Pri zastavení** | Nastaviť správanie motora pri zastavení |
| Predvoľby zrýchlenia hubu | Motor → **Zrýchlenie hubu** | Nastaviť zrýchlenie, Nastaviť spomalenie |
| Rýchlosť, poloha, výkon a prúd ako vstup | [Vstup Hub](/docs/Application/Links/Blocks/InputBlocks#src-hub) | Rýchlosť, Poloha, Relatívna poloha, Výkon |

## Technic Move Hub {#technic-move-hub}

Hub diaľkovo ovládaných áut LEGO® Technic (Porsche GT4 e-Performance, Lamborghini Revuelto, Batmobile™ Tumbler).

- Pohon, riadenie a svetlá sa ovládajú podľa funkcie, nie podľa portu.
- **Riadenie** si samo kalibruje hrebeň.
- **Brzda**, **Boost** (výkonový režim) a **Výkonový impulz** (iba s konfiguráciou Batmobile™ Tumbler).
- **Konfigurácie hubu**: profil auta nahráte do hubu cez **Moje huby → Vybrať konfiguráciu**. Pozrite si [Konfigurácie Technic Move Hubu](/docs/Application/Hubs/TechnicMoveHubConfigurations).
- Logické bloky: bloky profilu auta (*spustiť motory*, *nastaviť riadiaci rám na*, *nastaviť brzdu motorov*, *výkonový impulz*, *zapnúť svetlá*, *nastaviť režim napájania*) alebo bežné bloky pre porty: motory `A`, `B` (pohon) a `C` (riadenie; *kalibrovať hrebeň* na `C`, potom *ísť na relatívnu pozíciu*), svetlá `1`–`6` jednotlivo, náklon, zrýchlenie a orientácia. Na jednom hube používajte iba jeden spôsob: oba ovládajú tie isté motory a svetlá. Pozrite si [Motory → Technic Move Hub](/docs/Application/BlockBuilder/Blocks/Motors#technic-move-hub).
- Rýchle prepojenia: **Ovládanie** v bloku Hub volí **Profil auta** (riadky poháňajú, riadia a prepínajú svetlá) alebo **Porty** (motory `A`, `B`, `C` a svetlá `1`–`6`, ako pri ostatných huboch). Pozrite si [Blok Hub a porty → Technic Move Hub](/docs/Application/Links/HubsAndPorts#technic-move-hub). [Vstup Hub](/docs/Application/Links/Blocks/InputBlocks#src-hub) dokáže čítať aj jeho náklon, zrýchlenie a rýchlosť otáčania.

## BuWizz 2.0 {#buwizz-20}

- **Režim výkonu**: Pomaly, Normálny, Rýchlo, Ludicrous. Rýchle prepojenia: operácia [Režim výkonu](/docs/Application/Links/Blocks/OutputBlocks#op-powermode); Logické bloky: *BuWizz 2 nastaviť režim napájania*.
- Aktuálny režim výkonu, **výstupné napätie** a prúd motora ako vstupy. Bez záťaže je výstupné napätie asi 6,3 V v režime Pomaly, 7,7 V v režime Normálny, 9,15 V v režime Rýchlo a 10,5 V v režime Ludicrous.
- Jednoduché riadenie rýchlosti na portoch 1–4: bez riadenia polohy.

## BuWizz 3.0 Pro {#buwizz-30-pro}

- LED **Farba portu** na portoch 1–4: zo zoznamu alebo ako RGB ([Farba portu](/docs/Application/Links/Blocks/OutputBlocks#op-portcolor); *BuWizz 3 nastaviť farbu LED*).
- Prúd motora ako vstup, relatívne polohy.
- Motory so senzorom (Technic L a XL, SPIKE, Robot Inventor a sivé uhlové motory) na portoch 1–4 bežia s reguláciou rýchlosti: hub drží nastavenú rýchlosť, takže sa točia rovnomerne aj pri nízkej rýchlosti (zhruba od 20 %). Pri zastavení dobiehajú voľnobehom. Jednoduché motory, svetlá a porty A a B fungujú ako predtým.
- Motory BOOST (zo súpravy s BOOST Move Hub) na BuWizz 3.0 Pro nefungujú: hub ich rozpozná len občas a motor sa netočí správne.

## SBrick a SBrick Plus {#sbrick-and-sbrick-plus}

- Motory a svetlá s riadením rýchlosti.
- Bez riadenia polohy: Servo, Otočiť o stupne a Ísť do polohy nie sú k dispozícii.
- Pri zastavení motory dobiehajú voľnobehom; brzdu ani držanie pri SBricku zvoliť nemožno.
- Písmená portov A–D v MOCPilote sú tie, ktoré sú vytlačené na hube.
- Napätie batérie sa zobrazuje vo voltoch; percento batérie je približné (počítané v rozsahu 4,8–9 V).
- Senzory na portoch SBricku Plus (cez adaptéry) zatiaľ nie sú podporované.

## Mould King 4.0 a 6.0 {#mould-king-40-and-60}

- Iba príkazy: žiadne senzory, žiadne tlačidlá, žiadna spätná väzba o pripojení.
- **Ovládací kanál** A, B alebo C: operácia [Kanál](/docs/Application/Links/Blocks/OutputBlocks#op-channel) v Rýchlych prepojeniach, blok *MouldKing nastaviť riadiaci kanál* v Logických blokoch alebo **Vyberte kanál** v Mojich huboch.
- Najviac 3 Mould King 4.0 alebo 1 Mould King 6.0 na profil a v profile iba jeden typ Mould King.

## Robot Inventor (LEGO® Large Hub) {#robot-inventor-lego-large-hub}

Všetko o pripojení, firmvéri a blokoch: [Hub MINDSTORMS Robot Inventor](/docs/Application/Hubs/RobotInventorHub).

- **LED matica**: v Rýchlych prepojeniach ukazovateľ úrovne, číslo alebo obrázok; v Logických blokoch text a pixely.
- **Svetlá senzora vzdialenosti** („oči“ senzora).
- **Detekcia zaseknutia** a výkon motora.
- Všetky bloky aplikácie Robot Inventor: [Pohyb](/docs/Application/BlockBuilder/Blocks/Movement), zvuky a hudba hubu, gestá, vybočenie, senzor sily, rádio medzi hubmi.
- Klasický Bluetooth (nie je k dispozícii na iPhone a iPade) alebo kábel USB vo Windows a na Macu.

## Huby LEGO® s farebnou LED {#lego-hubs-with-a-colour-led}

Technic, City, BOOST, Technic Move, WeDo 2.0, Robot Inventor a diaľkový ovládač: farbu LED hubu môžete nastaviť zo zoznamu alebo ako RGB ([LED hubu](/docs/Application/Links/Blocks/OutputBlocks#hub-led) v Rýchlych prepojeniach, *nastaviť farbu LED na* v Logických blokoch).

## Diaľkový ovládač LEGO® Powered Up {#lego-powered-up-remote-control}

Jeho tlačidlá sú vstupy, takže model môžete cez MOCPilot riadiť fyzickým ovládačom (Rýchle prepojenia: vstup **Hub** → Tlačidlo; Logické bloky: udalosti tlačidiel hubu).

- Tlačidlá: +, červené a − na strane A (vľavo) a na strane B (vpravo) a zelené tlačidlo v strede. Logické bloky ich nazývajú `A +`, `A červené`, `A −`, `B +`, `B červené`, `B −` a `zelené`; Rýchle prepojenia ich nazývajú **Tlačidlo A +**, **Tlačidlo A červené**, **Tlačidlo A −**, **Tlačidlo B +**, **Tlačidlo B červené**, **Tlačidlo B −** a **Zelené tlačidlo**.
- Každé tlačidlo funguje samostatne, takže môžete držať niekoľko naraz: napríklad na jednej strane držať plyn a druhou zatáčať.
- Ovládač hlási úroveň batérie v percentách a farbu jeho LED možno meniť (pozri vyššie).

## Vstavané senzory {#built-in-sensors}

Úroveň a napätie batérie, teplota dosky, náklon (pitch, roll, yaw), zrýchlenie a orientácia sú k dispozícii na huboch, ktoré ich majú. Nastavte **Orientácia hubu** (Rýchle prepojenia) alebo *nastaviť orientáciu náklonu* (Logické bloky) podľa toho, ako je hub namontovaný.

V Logických blokoch hlásia huby Technic Hub, Technic Move Hub, Robot Inventor a SPIKE Prime aj svoju rýchlosť otáčania (gyroskop, *rýchlosť otáčania (°/s)*) a Technic Hub a BOOST Move Hub hlásia prúd, ktorý odoberajú (*prúd (mA)*). Pozri [Senzory](/docs/Application/BlockBuilder/Blocks/Sensors#hub-state).
