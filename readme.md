# VRS-drone

Semestrálny projekt na predmet VRS, zimný semester 2026/2027.

### Zadanie

Cieľom je naprogramovať dron, ktorého riadenie zabezpečuje mikrokontrolér STM32F405 osadený na riadiacej doske SpeedyBee (flight controller, FC). Stabilizáciu dronu zabezpečí gyroskop a akcelerometer, ktoré sú súčasťou FC, a držanie výšky barometer. Dron sa bude dať ovládať diaľkovým ovládačom a samotná regulácia bude riešená pomocou PID regulátora. Telemetrické dáta sa budú posielať cez Wi-Fi (asi). Stabilizácia sa bude testovať na gimbale.

## Hardvér

| Komponent | ks | Popis |
|---|---|---|
| SpeedyBee F405 V4 | 1 | Riadiaca doska s STM32F405RGT6 |
| ICM-42688-P (na doske) | 1 | Akcelerometer a gyroskop |
| SPL06 (na doske) | 1 | Barometer |
| SpeedyBee BLS 4-in-1 | 1 | ESC pre všetky 4 motory, 6S |
| Motor SpeedyBee 2306.5, 1800 KV | 4 | Bezkefkový motor |
| Vrtuľa | 4 | – |
| Rám | 1 | Vytlačený na 3D tlačiarni |
| LiPo batéria + nabíjačka | – | 6S |
| SpeedyBee Nano 2.4G RX | 1 | ELRS prijímač s externou anténou |
| Raspberry Pi Zero 2 W | 1 | – |

## Stavy dronu

```mermaid
flowchart LR
    DIS([DISARMED]) -- "arm + splnené podmienky" --> ARM([ARMED])
    ARM -- "plyn" --> FLY([FLYING])
    FLY -- "pristátie pilotom" --> ARM
    FLY -- "strata spojenia /<br/>kritická batéria" --> LAND([LANDING])
    LAND -- "dosadnutie" --> DIS

    LAND -. "spojenie obnovené<br/>a batéria v poriadku" .-> FLY
    ARM -. "disarm / strata spojenia" .-> DIS
    FLY -. "disarm / prevrátenie /<br/>porucha IMU" .-> DIS
    LAND -. "disarm / prevrátenie /<br/>porucha IMU" .-> DIS
```

| Stav | Čo robia motory |
|---|---|
| `DISARMED` | Stoja, ESC dostáva nulový plyn |
| `ARMED` | Stoja, sú pripravené a čaká sa na plyn |
| `FLYING` | Regulácia beží, dron riadi pilot ovládačom |
| `LANDING` | Regulácia beží, náklon sa vyrovná na nulu a plyn pomaly klesá |
 
## Rozdelenie úloh
 
**Samuel Šubika**
- *Senzorika:* IMU, laserový diaľkomer, sprostredkovanie použiteľných dát na riadenie cez I2C.
- *Modelovanie:* Návrh gimbalu

**Matúš Ondrejka**
- *Komunikácia:* Ovládanie, rádiový modul, binárny protokol s CRC8, telemetria, failsafe pri strate spojenia, aplikácie pre PC aj telefón.

**Filip Král**
- *Pohon:* Ovládanie motorov pomocou PWM, meranie stavu batérie pomocou A/D prevodníka (súčasť FC). Failsafe: v prípade zlyhania motorov alebo vybitej batérie bezpečné pristátie dronu a vypnutie motorov.

  
**Jakub Kleman**
- *Regulácia:* Kaskádové PID regulátory (vonkajšia slučka pre uhol náklonu, vnútorná pre uhlovú rýchlosť z gyroskopu), PID pre držanie výšky podľa laserového diaľkomera. Mixér motorov: prepočet výstupov regulátorov na PWM pre 4 motory. Ladenie konštánt na gimbale, anti-windup a nulovanie regulátorov pri vypnutých motoroch.
---

## Flashovanie

> Pred flashovaním odpoj LiPo batériu, na napájanie stačí USB.

1. Drž tlačidlo **BOOT**, pripoj dosku k PC cez USB a tlačidlo pusti. STM32 bude v režime DFU.
2. Otvor **STM32CubeProgrammer**.
3. Ako spôsob pripojenia vyber **USB** a klikni na tlačidlo obnovenia vedľa položky **Port**. Mal by sa zobraziť port, napríklad `USB1`.
4. Klikni na **Connect**. Ak sa vpravo dole zobrazia informácie o doske, si pripojený.
5. V **STM32CubeIDE** skompiluj projekt (Build). Vznikne súbor **.elf**.
6. V CubeProgrammeri otvor **Erasing & Programming** a cez **Browse** vyber súbor **.elf**. 
7. Zaškrtni **Verify programming** a klikni na **Start Programming**.
8. Po úspešnom nahratí klikni na **Disconnect**, odpoj dosku a znova ju pripoj, tentoraz **bez držania tlačidla BOOT**. Doska sa spustí v normálnom režime a program sa rozbehne.

> V režime DFU nahraný program nebeží.

>  Používaj výhradne súbory s príponou .elf.

### Port sa nezobrazuje

- Najskôr over, či systém dosku vôbec vidí a či máš dátový kábel.
- Ak ju systém vidí, s najväčšou pravdepodobnosťou ide o chýbajúce práva k USB. Nastav ich takto:

```bash
sudo cp ~/STMicroelectronics/STM32Cube/STM32CubeProgrammer/Drivers/rules/50-usb-conf.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
```
Potom dosku odpoj a znova pripoj s podržaným tlačidlom BOOT.

Ak sa po tomto návode podarí niekomu niečo doj**** s bootloaderom, tak ja už neviem...
## Otvorené otázky
- Môže byť rádiový modul Seeed Studio XIAO ESP32-S3 Sense namiesto ESP32-C3 SuperMini? Má kameru OV2640 a 8 MB PSRAM – [AliExpress](https://www.aliexpress.com/item/1005008416980328.html), detaily v [Komunikacia/README.md](Komunikacia/README.md).

 
## Stav vypracovania

**Príprava**
- [X] Vypracovanie špecifikácie
- [X] Požičanie dronu od Tomáša
- [X] Naštudovanie hardvéru dronu

**Základné ovládače**
- [X] Nastavenie CLK a vytvorenmie projektu
- [ ] Test nahratia kodu do FC
- [ ] Meranie napätia batérie pomocou A/D prevodníka
- [ ] Meranie odberu prúdu pomocou A/D prevodníka
- [ ] Výpočet stavu batérie v % z údajov nameraných A/D prevodníkom
- [ ] Kalibracia ESC 
- [ ] Test motorov (bez vrtúľ)
- [ ] Ovládanie motorov pomocou PWM
- [ ] Driver pre IMU (čítanie a spracovanie dát)

**Komunikácia**
- [ ] Diaľkové ovládanie
- [ ] Telemetria
- [ ] Odosielanie stavu batérie operátorovi dronu

**Stabilizácia na gimbale**
- [ ] Návrh gimbalu
- [ ] Zostrojenie gimbalu
- [ ] Návrh regulátora a test stability na gimbale
- [ ] Ovládanie dronu na gimbale

**Let**
- [ ] Failsafe: bezpečné pristátie pri poklese batérie pod 15 %
- [ ] Test letu a držanie výšky

## Poznámky

- Nastavil som frekvencie zberníc **AHB** a **APB**. **Nemeňte ich.** Ak ich chcete zmeniť, najskôr sa poraďte.
- Pri programovaní si vždy vytvorte novú branch z branche `develop`. Keď implementujete novú funkciu, vytvorte merge request do branche `develop`.
- Do branche `main` budeme mergovať až vtedy, keď bude dron fungovať.
- Kód píšte len medzi komentáre `/* USER CODE BEGIN */` a `/* USER CODE END */`. Ak ho napíšete inde, po opätovnom vygenerovaní projektu v CubeMX sa vaše zmeny vymažú.