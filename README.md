# TH Meter

Live DPS-meter og "bliv stærkere"-coach til **AION 2** på Windows.

## ⬇️ Download

**[Hent den nyeste THMeter.exe](https://github.com/Thauderdk/thmeter/releases/latest/download/THMeter.exe)**

Du får kun én fil, og der er ikke noget at installere. Læg `THMeter.exe` et sted, du selv ejer, fx på skrivebordet eller i Dokumenter, og dobbeltklik på den.

> **Windows-advarsel:** Første gang viser Windows måske "Windows beskyttede din pc", fordi appen ikke er signeret.
> Klik **Flere oplysninger** → **Kør alligevel**.

## Det kan den

- **Live DPS:** din og gruppens skade, live og som overlay oven på spillet. Overlayet nulstilles selv efter kamp.
- **Get Stronger:** din karakter holdt op mod den aktuelle meta-build, trin for trin. Den viser gear, soul binding-linjer, Daevanion og skills.
- **Soul binding-dom:** når du rerolle, siger appen med det samme **KEEP** eller **ROLL AGAIN**.
- **Fremskridt:** appen opdager selv, når du er blevet stærkere, og gemmer det.
- **Advarsel ved spilopdateringer:** hvis spillet bliver patchet og tallene måske er forkerte, får du besked.

## Krav

- Windows 10 eller 11 (64-bit).
- Den gratis **[Npcap](https://npcap.com/#download)**-driver. Sæt flueben i **"WinPcap API-compatible mode"** under installationen.
- Start TH Meter, og log så ind i AION 2. Karakteren bliver fundet automatisk.

## Opdateringer

TH Meter opdaterer sig selv. Den tjekker her for nye versioner ved start og hver 6. time. Hver fil kontrolleres med en checksum, før den bliver installeret, og den nye version starter næste gang du åbner appen. Du kan også klikke **Restart now**. Funktionen kan slås fra under *Settings → TH Meter updates*.

## Dine data

Alt bliver på din egen pc, i `%LocalAppData%\THMeter`. Exe-filen indeholder ingen personlige data, så du trygt kan dele den.

## Vigtigt

TH Meter læser spillets netværkstrafik passivt via Npcap. Intet bliver sendt til eller ændret i spillet. At læse spillets trafik kan alligevel være i strid med spillets brugsvilkår, så **brug den på eget ansvar**.

Dette repository indeholder kun udgivelserne. Licenser for den open source-kode, som TH Meter bygger på, står i [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
