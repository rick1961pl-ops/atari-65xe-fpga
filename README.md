# Atari 65XE / 130XE on FPGA (Spartan-6) + STM32H523

**PL | [EN below](#english)**

---

## Po polsku

### Czym jest to repozytorium

To **prezentacja mojego projektu hobbystycznego**: komputera zgodnego z Atari 65XE/130XE zrealizowanego w układzie FPGA Spartan-6 XC6SLX9 (środowisko Xilinx ISE 14.7) z mikrokontrolerem STM32H523 jako układem pomocniczym. Wyjścia obrazu: HDMI (z dźwiękiem) i VGA.

To **nie jest instrukcja budowy ani projekt open source**. Udostępniam gotowe pliki do uruchomienia, schemat płytki i testy. **Kod źródłowy rdzenia FPGA nie jest publikowany.** Każdy, kto chce zbudować własną wersję, może to zrobić samodzielnie, a zainteresowanym chętnie doradzę (kontakt poniżej).

Projekt opisuję w serii filmów na YouTube oraz w wątku na forum Elektroda (użytkownik `rpal`).

**Kontakt:** zainteresowanym doradzam i udzielam informacji o projekcie oraz udostępnionych plikach pod adresem **info@retro.aurora.com.pl**.

### Zawartość repozytorium

| Plik | Opis |
|---|---|
| `atari65.bit`, `atari65.bin` | Bitstream FPGA komputera Atari. **Zawiera AltirraOS i Altirra BASIC, nie oryginalne ROM-y Atari.** |
| `testHDMI.bit`, `testHDMI.bin` | Bitstream z obrazem testowym HDMI/VGA (sprawdzenie wyjścia obrazu niezależnie od komputera Atari). Ta sama zawartość w dwóch formatach (patrz niżej). |
| `H523USB.bin` | Firmware mikrokontrolera STM32H523. |
| `main.ucf` | Plik ograniczeń ISE z przypisaniem pinów FPGA (SRAM, wideo HDMI/VGA, audio, SIO, SPI, przyciski) i zegarów. Dotyczy `atari65.*`; zgodny ze schematem v1.3. Służy do sprawdzenia, które wyprowadzenie układu obsługuje który sygnał, np. przy budowie własnej płytki, na której mają działać te bitstreamy. |
| `atari-1_3HDMIv1.pdf` | Schemat płytki, wersja 1.3 z HDMI. |
| `atari-1_3HDMIv1.zip` | Pliki Gerber płytki, wersja 1.3 z HDMI (format Eagle CAM, 4 warstwy miedzi, wymiary ok. 150 × 64 mm), zgodne ze schematem. Do użytku prywatnego i niekomercyjnego; sprzedaż płytek nie jest dozwolona. Na płytce jest nadruk z informacją o autorze. |
| `KLAUS.XEX` | Test funkcjonalny procesora 6502 (Klaus Dormann). |
| `BCDTEST.XEX` | Test trybu dziesiętnego (BCD) procesora 6502 (Bruce Clark). |
| `ILLEGAL.XEX` | Test niedokumentowanych opkodów (Blargg, `instr_test-v5`) w wersji na Atari. |
| `tests_src.zip` | Źródła testów i nakładki dla Atari, wraz z informacją o autorach i licencjach (`NOTICE.txt`). |
| `xexrun.zip` | Kompletny katalog projektu (VS Code) mojego narzędzia do wysyłania plików `.XEX` na Atari przez port szeregowy, wraz ze źródłami. |
| `loadcopy.exe` | Program na PC (Windows) do wymiany plików z kartą SD w STM32 przez port COM (wysyłanie, pobieranie, aktualizacja firmware STM32) oraz do pracy z obrazami dysków ATR (lista plików, dodawanie, wyjmowanie, usuwanie, nowy obraz, kontrola). |
| `loadcopy-instrukcja.pdf` | Instrukcja obsługi programu `loadcopy.exe` (po polsku). |
| `player.zip` | Kompletny katalog projektu (VS Code, `cc65`) mojego odtwarzacza plików WAV na Atari, wraz ze źródłami. |

### Pliki `.bit` i `.bin` – czym się różnią

Dotyczy to wyłącznie plików FPGA (`atari65.*`, `testHDMI.*`). Plik `H523USB.bin` to firmware mikrokontrolera STM32 i nie ma związku z formatem `.bit`.

Oba pliki z tej samej pary (np. `atari65.bit` i `atari65.bin`) zawierają te same dane konfiguracji FPGA. Różnią się tylko opakowaniem:

- **`.bit`** to plik wygenerowany przez Xilinx ISE z dodatkowym nagłówkiem (nazwa projektu, typ układu, data i godzina budowy). Narzędzia Xilinxa (iMPACT, programatory JTAG) go rozpoznają, więc jest to wygodny format do zwykłego wgrywania do FPGA przez JTAG.
- **`.bin`** to same surowe dane konfiguracji, bez nagłówka. Jest o kilkadziesiąt bajtów mniejszy. Używa się go tam, gdzie konfigurację ładuje inny układ lub program (np. programator pamięci Flash), bo nagłówek nie jest wtedy potrzebny.

Efekt na układzie jest identyczny. Jeśli nie wiesz, którego użyć, weź `.bit`.

### ROM-y systemowe

W bitstreamie użyte są **AltirraOS** (system operacyjny XL/XE) oraz **Altirra BASIC 1.59**, autor: Avery Lee. Są to wolne zamienniki, stworzone właśnie po to, żeby nie zależeć od praw autorskich do oryginalnych ROM-ów Atari. **Oryginalne ROM-y Atari nie są częścią tego repozytorium ani żadnego opublikowanego pliku.** Prawa autorskie do AltirraOS i Altirra BASIC należą do Avery'ego Lee, a warunki ich licencji określa autor; informacje o licencji: https://www.virtualdub.org/altirra.html. Nie zmieniałem tych ROM-ów.

Różnica względem oryginalnego OS: bajt rewizji w `$FFF7` ma wartość 0 (oryginalny OS w rewizji 2 zwraca tam wartość 2). Programy, które odczytują rewizję OS, mogą się różnić.

### Testy procesora

Testy uruchomiłem **na sprzęcie** (ten układ FPGA), nie tylko w emulatorze.

| Test | Autor | Wynik |
|---|---|---|
| Funkcjonalny test 6502 | Klaus Dormann | `TEST ZALICZONY` |
| Test trybu dziesiętnego | Bruce Clark | `ERROR = 0` |
| Niedokumentowane opkody | Blargg (Shay Green), `instr_test-v5` | wszystkie zaliczone **oprócz `AB` (ATX/LXA)** |
| Testy CPU z pakietu Acid800 | autorzy Acid800 | zaliczone |

Kilka uwag, żeby wynik był możliwy do odtworzenia:

- **Opkod `$AB` (LXA/ATX)** jest niestabilny na prawdziwym NMOS 6502: wynik zależy od "stałej magicznej", która różni się między egzemplarzami układu. Mój rdzeń używa stałej `$00`, tak samo jak emulator Altirra i Acid800. Test Blargga (wersja z NES) oczekuje innej wartości, więc ten jeden opkod jest zgłaszany jako różnica. Emulator Altirra zgłasza dokładnie ten sam opkod.
- **Test Blargga** zawiera sumy kontrolne wyliczone dla procesora **bez trybu dziesiętnego** (NES). Dla opkodów wrażliwych na tryb dziesiętny (ADC, SBC, ARR, RRA, ISC), sumy kontrolne zostały przeliczone dla NMOS 6502 z trybem dziesiętnym przy pomocy emulatora referencyjnego. Emulator ten został sprawdzony na oryginalnych sumach kontrolnych z NES (wszystkie testy 02–09 przechodzą). Pozostałe sumy kontrolne są oryginalne.
- Test Blargga wykrył w moim rdzeniu błąd w instrukcji `ARR` w trybie dziesiętnym. **Został poprawiony** i po poprawce test przechodzi.
- Testy Dormanna i Blargga zostały przeniesione na Atari (wersja dla `ca65`/`cc65`). Źródła testów i nakładki dla Atari znajdują się w archiwum `tests_src.zip` (z informacją o autorach i licencjach).

### Autorzy i licencje testów

- **Klaus Dormann**, test funkcjonalny 6502/65C02: <https://github.com/Klaus2m5/6502_65C02_functional_tests>. Port dla `ca65`: amb5l.
- **Bruce Clark**, test dziesiętny 6502.
- **Blargg (Shay Green)**, `instr_test-v5`.

Testy rozpowszechniam na zasadach licencji ich autorów (patrz `NOTICE.txt` w `tests_src.zip` oraz repozytoria ich autorów).

### Znane ograniczenia

- Jeden opkod w teście Blargga (`AB`) różni się od wzorca z NES; patrz wyżej.
- Bajt rewizji OS w `$FFF7` jest równy 0 (AltirraOS).
- Projekt jest w trakcie rozwoju; brak gwarancji kompatybilności ze wszystkimi programami.

### Licencja i zastrzeżenia

- Pliki mojego autorstwa (bitstreamy, firmware, schemat, pliki Gerber, plik ograniczeń `main.ucf`, narzędzia) można używać **do celów prywatnych i niekomercyjnych**. Dalsze rozpowszechnianie dozwolone jest tylko w niezmienionej postaci razem z tym README. **Nie zgadzam się na jakiekolwiek zastosowanie komercyjne** tych plików i projektu, w tym na sprzedaż płytek, bitstreamów, firmware'u lub urządzeń z nich zbudowanych.
- Pliki innych autorów (testy, AltirraOS, Altirra BASIC) podlegają licencjom ich autorów.
- Wszystko udostępniam **bez żadnej gwarancji**, na własną odpowiedzialność użytkownika.
- „Atari” i pozostałe nazwy są znakami towarowymi ich właścicieli. Używam ich wyłącznie do określenia zgodności. Projekt nie jest związany z Atari ani żadnym producentem.

---

## English

### What this repository is

This is a **presentation of my hobby project**: an Atari 65XE/130XE-compatible computer implemented in a Xilinx Spartan-6 XC6SLX9 FPGA (ISE 14.7) with an STM32H523 microcontroller as a companion. Video output: HDMI (with audio) and VGA.

This is **not a build guide and not an open-source project.** I provide ready-to-run files, the board schematic and the tests. **The source code of the FPGA core is not published.** Anyone is free to build their own version, and I am happy to advise interested people (contact below).

I document the project in a YouTube series and in a thread on the Elektroda forum (user `rpal`).

**Contact:** I advise interested people and provide information about the project and the published files at **info@retro.aurora.com.pl**.

### Repository contents

| File | Description |
|---|---|
| `atari65.bit`, `atari65.bin` | FPGA bitstream of the Atari computer. **It contains AltirraOS and Altirra BASIC, not original Atari ROMs.** |
| `testHDMI.bit`, `testHDMI.bin` | Bitstream with an HDMI/VGA test pattern (checks the video output independently of the Atari core). The same content in two formats (see below). |
| `H523USB.bin` | Firmware for the STM32H523 microcontroller. |
| `main.ucf` | ISE constraints file with the FPGA pin assignment (SRAM, HDMI/VGA video, audio, SIO, SPI, buttons) and clocks. It applies to `atari65.*` and matches schematic v1.3. It shows which device pin carries which signal, e.g. when building your own board that is meant to run these bitstreams. |
| `atari-1_3HDMIv1.pdf` | Board schematic, version 1.3 with HDMI. |
| `atari-1_3HDMIv1.zip` | Gerber files of the board, version 1.3 with HDMI (Eagle CAM output, 4 copper layers, about 150 × 64 mm), matching the schematic. For private, non-commercial use only; selling boards is not permitted. The board carries a silkscreen notice with the author's details. |
| `KLAUS.XEX` | 6502 functional test (Klaus Dormann). |
| `BCDTEST.XEX` | 6502 decimal-mode (BCD) test (Bruce Clark). |
| `ILLEGAL.XEX` | Undocumented-opcode test (Blargg, `instr_test-v5`), Atari version. |
| `tests_src.zip` | Sources of the tests and of the Atari wrapper, with authors and licences (`NOTICE.txt`). |
| `xexrun.zip` | Complete VS Code project directory of my tool for sending `.XEX` files to the Atari over a serial port, with sources. |
| `loadcopy.exe` | PC program (Windows) for exchanging files with the SD card in the STM32 over a COM port (sending, downloading, STM32 firmware update) and for working with ATR disk images (list, add, extract, delete, new image, check). |
| `loadcopy-instrukcja.pdf` | User manual of `loadcopy.exe` (in Polish). |
| `player.zip` | Complete VS Code (`cc65`) project directory of my WAV player for the Atari, with sources. |

### `.bit` vs `.bin` files

This applies only to the FPGA files (`atari65.*`, `testHDMI.*`). `H523USB.bin` is firmware for the STM32 microcontroller and is unrelated to the `.bit` format.

The two files of a pair (e.g. `atari65.bit` and `atari65.bin`) contain the same FPGA configuration data. Only the packaging differs:

- **`.bit`** is the file generated by Xilinx ISE with an additional header (design name, device type, build date and time). Xilinx tools (iMPACT, JTAG programmers) recognise it, so it is the convenient format for ordinary loading into the FPGA over JTAG.
- **`.bin`** is the raw configuration data without a header. It is a few dozen bytes smaller. It is used where another chip or program loads the configuration (e.g. a Flash programmer), because the header is not needed there.

The result on the device is identical. If unsure, use `.bit`.

### System ROMs

The bitstream uses **AltirraOS** (XL/XE operating system) and **Altirra BASIC 1.59** by Avery Lee. They are free replacements created specifically to avoid depending on the copyright of the original Atari ROMs. **Original Atari ROMs are not part of this repository or of any published file.** Copyright of AltirraOS and Altirra BASIC belongs to Avery Lee and the licence terms are set by the author; licence information: https://www.virtualdub.org/altirra.html. These ROMs were not modified.

Difference from the original OS: the revision byte at `$FFF7` is 0 (the original revision 2 OS reports 2). Programs that read the OS revision may behave differently.

### CPU tests

I ran the tests **on hardware** (this FPGA), not only in an emulator.

| Test | Author | Result |
|---|---|---|
| 6502 functional test | Klaus Dormann | `TEST ZALICZONY` (passed) |
| Decimal-mode test | Bruce Clark | `ERROR = 0` |
| Undocumented opcodes | Blargg (Shay Green), `instr_test-v5` | all pass **except `AB` (ATX/LXA)** |
| CPU tests from the Acid800 suite | Acid800 authors | passed |

Notes, so that the results can be reproduced:

- **Opcode `$AB` (LXA/ATX)** is unstable on real NMOS 6502: the result depends on a "magic constant" that differs between chips. My core uses `$00`, like the Altirra emulator and Acid800. Blargg's test (the NES version) expects a different value, so this single opcode is reported as a difference. The Altirra emulator reports exactly the same opcode.
- **Blargg's test** contains checksums computed for a CPU **without decimal mode** (NES). For opcodes affected by decimal mode (ADC, SBC, ARR, RRA, ISC), the checksums were recomputed for an NMOS 6502 with decimal mode, using a reference emulator. That emulator was verified against the original NES checksums (all tests 02–09 pass). All other checksums are original.
- Blargg's test found a bug in my core's `ARR` instruction in decimal mode. **It was fixed** and the test passes after the fix.
- The Dormann and Blargg tests were ported to the Atari (`ca65`/`cc65` versions). The sources of the tests and of the Atari wrapper are in the archive `tests_src.zip` (with information on authors and licences).

### Test authors and licences

- **Klaus Dormann**, 6502/65C02 functional test: <https://github.com/Klaus2m5/6502_65C02_functional_tests>. `ca65` port: amb5l.
- **Bruce Clark**, 6502 decimal test.
- **Blargg (Shay Green)**, `instr_test-v5`.

I distribute the tests under their authors' licences (see `NOTICE.txt` in `tests_src.zip` and their authors' repositories).

### Known limitations

- One opcode in Blargg's test (`AB`) differs from the NES reference; see above.
- The OS revision byte at `$FFF7` is 0 (AltirraOS).
- The project is a work in progress; compatibility with all programs is not guaranteed.

### Licence and disclaimers

- The files I authored (bitstreams, firmware, schematic, Gerber files, the `main.ucf` constraints file, tools) may be used **for private, non-commercial purposes**. Redistribution is allowed only unmodified and together with this README. **I do not agree to any commercial use** of these files and of the project, including selling boards, bitstreams, firmware or devices built from them.
- Files by other authors (tests, AltirraOS, Altirra BASIC) are covered by their authors' licences.
- Everything is provided **without any warranty**, at the user's own risk.
- "Atari" and other names are trademarks of their owners. I use them only to indicate compatibility. This project is not affiliated with Atari or any manufacturer.
