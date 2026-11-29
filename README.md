# Hardware Hacking: Upplåsning av UEFI BIOS via SPI Flash Dumping

![Method](https://img.shields.io/badge/Method-SPI_Flash_Dumping-blue)
![Target](https://img.shields.io/badge/Target-HP_ProBook_440_G6-informational)
![Chip](https://img.shields.io/badge/IC-GigaDevice_GD25B127DSIG-orange)
![Tools](https://img.shields.io/badge/Tools-CH341A_%7C_UEFITool_%7C_ImHex-success)

**Direkt hårdvaruåtkomst och binär analys av UEFI NVRAM.** Denna technical write-up dokumenterar hur ett okänt administratörslösenord i UEFI BIOS på en **HP ProBook 440 G6** kringgicks genom fysisk avläsning av moderkortets SPI-flashminne, manuell hex-patchning av NVRAM-variabelns statusbyte samt återflashning – utan att radera datorns unika DMI-data (serienummer och produkt-ID).

> [!WARNING]
> **Ansvarsfriskrivning & Hårdvarurisk:** Denna dokumentation är framtagen i utbildningssyfte på egen hårdvara. Direkt manipulering av SPI-flashminne medför risk för permanent skada (*bricking*) eller elektrisk skada om fel spänningsnivå (3,3 V vs 1,8 V) används. Koppla alltid bort både nätadapter och internt batteri innan du ansluter en SOP8-klämma, och verifiera alltid minst två identiska säkerhetskopior (checksums) innan chippet raderas.

---

## 📄 Innehåll

* [Bakgrund & Problemställning](#-bakgrund--problemställning)
* [Hårdvara, Verktyg & Måltavla](#️-hårdvara-verktyg--målplattform)
* [1. Demontering & Identifiering av SPI-chip](#1-demontering--identifiering-av-spi-chip)
* [2. Avläsning & Backup via CH341A](#2-avläsning--backup-via-ch341a)
* [3. Analys i UEFITool & Hex-patchning i ImHex](#3-analys-i-uefitool--hex-patchning-i-imhex)
* [4. Återflashning & Verifiering av DMI-data](#4-återflashning--verifiering-av-dmi-data)
* [Tekniska Utmaningar & Risker](#️-tekniska-utmaningar--risker)
* [Mina Slutsatser](#-mina-slutsatser)

---

## 📝 Bakgrund & Problemställning

På moderna företagsdatorer lagras UEFI-inställningar och administratörslösenord i icke-flyktigt flashminne (NVRAM) direkt på moderkortets SPI-chip, snarare än i ett batteridrivet CMOS-minne. Att koppla ur CMOS-batteriet eller nollställa standardinställningar påverkar därför inte BIOS-låset.

Ett vanligt misstag vid reparation är att flasha in en generisk BIOS-dump hämtad från nätet. Det låser visserligen upp datorn, men skriver samtidigt över **DMI/SMBIOS-regionen** – vilket resulterar i saknat serienummer, felaktigt produkt-ID och varningsmeddelanden vid uppstart (*"Machine is not in committed state"*). Genom att i stället dumpa datorns egna original-ROM och enbart invalidera lösenordsvariabeln i NVRAM bevaras all fabriksspecifik hårdvaruidentitet intakt.

![Administratörs lås av Bios](/bilder/00-bios-admin-lock.jpg)

---

## 🛠️ Hårdvara, Verktyg & Måltavla

| Kategori | Komponent / Verktyg | Specifikation / Roll |
| :--- | :--- | :--- |
| **Måltavla** | HP ProBook 440 G6 | Moderkort: `DA0X8JMB8E0 REV:E` |
| **SPI Flash-chip** | GigaDevice `GD25B127DSIG` | 16 MB (128 Mbit), SOIC-8 kapsling, 3,3 V logiknivå |
| **Programmerare** | CH341A USB Programmer + SOP8-klämma | Hårdvarugränssnitt för läsning/skrivning direkt på kretskortet (*In-Circuit*) |
| **Flash Mjukvara** | NeoProgrammer | Detektering av chip-ID, binär dumppning, radering och verifiering |
| **Firmware Analys** | UEFITool | Parsning av UEFI-volymer och lokalisering av NVRAM-sektionen |
| **Hex Editor** | ImHex | Binär inspektion och manuell ändring av NVRAM-variabelns header |

---

## 1. Demontering & Identifiering av SPI-chip

För att nå BIOS-chippet demonterades bottenplattan på datorn. Innan någon mät- eller programmeringsutrustning anslöts bröts all strömförsörjning helt genom att koppla ur laddaren och lossa batterikontakten från moderkortet.

1. Skruva loss bottenplattan och koppla omedelbart ur det interna litiumjonbatteriet.
2. Lokalisera det 8-pinnars SPI-flashchippet i närheten av EC/BIOS-kretsen på moderkortet (`DA0X8JMB8E0 REV:E`).
3. Läs av märkningen på kapslingen för att bekräfta modell och spänningskrav: **`GD25B127DSIG`** (3,3 V, 16 MB).
4. Identifiera **Pin 1** (markerad med en liten nedsänkt prick i hörnet på chippet) så att SOP8-klämmans röda ledare orienteras korrekt.

<img src="bilder/01-motherboard-spi-chip.jpg" alt="Moderkort och identifiering av GD25B127DSIG" width="50%">

---

## 2. Avläsning & Backup via CH341A

Eftersom CH341A-programmeraren arbetar med 3,3 V matchade den spänningsnivån för `GD25B127DSIG` direkt utan behov av en 1,8 V-adapter. SOP8-testklämman placerades rakt över chippets åtta ben.

1. Anslut CH341A till arbetsstationen och starta **NeoProgrammer**.
2. Klicka på **Detect** och verifiera att mjukvaran identifierar tillverkare och krets korrekt som **`GD25B127B / GD25B127D` (16 MB / 128 Mbit)**.
3. Läs ut chippets fullständiga innehåll två gånger till separata filer (`bios_dump_1.bin` och `bios_dump_2.bin`).
4. Jämför filernas SHA-256-hashvärden för att säkerställa att ingen kontaktstörning eller bitfel uppstod under läsningen:

```bash
sha256sum bios_dump_1.bin bios_dump_2.bin
```

![CH341A med SOP8-klämma ansluten och detekterad i NeoProgrammer](/bilder/02-ch341a-neoprogrammer-read.png)

> Först när båda dumparna gav identiska hashvärden sparades en orörd master-kopia (`bios_original_backup.bin`) innan arbetet gick vidare.

---

## 3. Analys i UEFITool & Hex-patchning i ImHex

Med en verifierad 16 MB-dump öppnades filen i **UEFITool** för att kartlägga flashminnets struktur (Flash Descriptor, Intel ME, BIOS-region och NVRAM).

1. Öppna `bios_dump_1.bin` i **UEFITool** och navigera till **BIOS region → NVRAM** där UEFI-variablerna lagras.
2. Lokalisera den lagrade autentiseringsvariabeln för administratörslösenordet i NVRAM-arean och notera dess exakta offset i binärfilen.
3. Öppna en arbetskopia (`bios_patched.bin`) i **ImHex** och hoppa till offset `0xA62BF0`.
4. I UEFI NVRAM-variabelns header (`AA 55`) styr den tredje byten (statusbyten på `0xA62BF2`) om variabeln är aktiv eller raderad. Genom att ändra statusbyten från `3F` (aktiv variabel) till `3C` (markerad som ogiltig/raderad) ignorerar UEFI-firmwaren lösenordsposten vid uppstart utan att struktur eller checksumma i övriga regioner rubbas:

```text
Offset     Före (Original)   Efter (Patchad)   Betydelse
0xA62BF0   AA 55 3F          AA 55 3C          NVRAM-variabelns statusbyte (0xA62BF2) ändrad från aktiv till ogiltig/raderad
```

![Hex-patchning i ImHex vid offset 0xA62BF0](bilder/03-imhex-nvram-patch.png)

---

## 4. Återflashning & Verifiering av DMI-data

Den modifierade filen (`bios_patched.bin`) laddades tillbaka in i **NeoProgrammer** för skrivning till SPI-chippet.

1. Välj **Erase** i NeoProgrammer för att tömma `GD25B127DSIG` och kontrollera med **Blank Check** att chippet är helt rent.
2. Öppna `bios_patched.bin` och kör **Write** följt av automatisk **Verify** för att bekräfta att varje skriven byte i flashminnet överensstämmer med den patchade filen.
3. Koppla loss SOP8-klämman, anslut det interna batteriet och skruva fast bottenplattan.
4. Starta datorn och tryck **`F10`** för att gå in i BIOS Setup.

![Upplåst UEFI BIOS med intakt DMI- och systeminformation](bilder/04-bios-unlocked-dmi-verified.jpg)

**Resultat:** BIOS öppnades direkt utan lösenordsfråga, och under *System Information* verifierades att datorns ursprungliga **Serial Number**, **Product ID (SKU)** och **UUID** var helt bevarade.

---

## ⚠️ Tekniska Utmaningar & Risker

1. **Känslig kontakt med SOP8-klämma (*In-Circuit*):** Eftersom chippet lästes av direkt på moderkortet utan avlöddning kan minimala rörelser i klämman ge korrupta bitar. Dubbel läsning med hash-verifiering var avgörande för att utesluta läsfel innan radering.
2. **Spänningsnivåer på SPI-bussen:** Äldre och vissa moderna bärbara datorer använder 1,8 V SPI-chip i stället för 3,3 V. Att koppla en standard-CH341A utan 1,8 V-nivåomvandlare till fel krets riskerar att förstöra både flashminnet och PCH/EC på moderkortet – databladet måste alltid kontrolleras före anslutning.
3. **Bevarande av DMI/SMBIOS-regioner:** Att ersätta hela BIOS-dumpen med en extern fil raderar fabrikskalibrering, MAC-adresser och serienummer. Riktad NVRAM-patchning i ImHex undvek helt behovet av HP:s interna BCU/DMI-återställningsverktyg.
4. **Restström på moderkortet:** Om batteriet inte kopplas bort före anslutning kan CH341A-programmerarens 3,3 V-matning backmata delar av moderkortets standby-kretsar, vilket både stör SPI-kommunikationen och riskerar kortslutning.

---

## 💡 Mina Slutsatser

* **Fysisk åtkomst kringgår mjukvaruskydd:** Ett UEFI BIOS-lösenord skyddar effektivt mot obehöriga ändringar via tangentbordet, men utgör inget kryptografiskt skydd mot en angripare med skruvmejsel och en enkel SPI-programmerare.
* **Helhetsförsvar kräver diskkryptering:** Eftersom startordning och BIOS-inställningar kan återställas fysiskt måste känslig data på lagringsenheter alltid skyddas med fullständig diskkryptering (t.ex. BitLocker eller LUKS) i kombination med TPM-bindning.
* **Icke-destruktiv binär analys är överlägsen:** Genom att kombinera UEFITool och ImHex för att förstå den faktiska datastrukturen i NVRAM gick det att lösa problemet kirurgiskt på en enda byte (`0xA62BF0`), med 100 % bibehållen systemidentitet.

---

**Författare:** Abdullah Althany  
**Linkedin:** [Linkedin.com/althany](https://www.linkedin.com/in/althany)  
**Datum:** November 2026
