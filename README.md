# Presentation StageDeck

**Professional live event presentation & multimedia playback system for Windows.**  
**Profesjonalny system do obsługi prezentacji i multimediów podczas konferencji, szkoleń oraz wydarzeń na żywo.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0078D6?logo=windows)](https://github.com/halsoft-pl/Presentation-StageDeck/releases/latest)
[![Language](https://img.shields.io/badge/UI%20Language-PL%20%7C%20ENG-2ecc71)](#)
[![Download](https://img.shields.io/badge/Download-Latest%20Release-2980b9)](https://github.com/halsoft-pl/Presentation-StageDeck/releases/latest)

![Presentation StageDeck Interface](./stagedeck_1.jpg)

---

## 🇬🇧 English

### Overview
**Presentation StageDeck** consists of two cooperating applications designed for seamless stage and conference production:
* **Presentation Dashboard** — the control console for managing event playlists, previewing files locally, monitoring the live stage output in real time, and controlling playback.
* **Presentation Player** — the full-screen stage output application displayed on a projector, LED wall, or external monitor.

### Operating Modes
1. **Two-PC Network Mode (LAN / Wi-Fi):** Run *Dashboard* on the operator's laptop and *Player* on the stage computer. Both apps discover each other automatically over the local network (UDP port `9001` / HTTP & WebSocket port `9000`).
2. **Built-in Wi-Fi Hotspot:** Create a direct wireless network directly from *Dashboard* when no venue router or internet access is available.
3. **Single-Device Mode (2nd Screen):** Run both *Dashboard* and the stage output on a single PC using an extended second monitor/projector.

### Key Features
* **Supported Formats:**
  * Presentations: `.pptx`, `.ppt` (native rendering via local Microsoft PowerPoint COM)
  * Documents & Graphics: `.pdf`, `.png`, `.jpg`, `.jpeg`, `.webp`
  * Video & Audio: `.mp4`, `.webm`, `.mov`, `.mkv`, `.m4v`, `.avi`, `.mpg`, `.mpeg`, `.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac`, `.flac`
* **Live PowerPoint Editing:** Open a presentation in PowerPoint directly from *Dashboard*, edit it, and press `Ctrl+S` to automatically refresh previews and sync changes to *Player*.
* **Real-Time Stage Preview:** Live JPEG preview stream from *Player* with slide/time progress, pause/resume, loop mode, and sequential auto-queue playback.
* **Remote Audio & Branding:** Adjust master system volume / mute on the *Player* PC remotely and upload a custom background logo shown when no presentation is active.
* **Bilingual Interface:** Instant switching between **Polish (PL)** and **English (ENG)**.

### System Requirements
* **OS:** Windows 10 or Windows 11 (64-bit)
* **Runtime:** Microsoft Edge WebView2 (pre-installed on Windows 11 and modern Windows 10)
* **Optional:** Microsoft PowerPoint installed locally (required for `.ppt` / `.pptx` playback and slide preview)

### Installation & First Run
1. Download **`PresentationStageDeck-Setup-1.0.0.exe`** from the [Releases](https://github.com/halsoft-pl/Presentation-StageDeck/releases/latest) page.
2. **Windows SmartScreen Notice:** Because the initial GitHub release binary is not yet signed with a commercial EV/OV Code Signing certificate, Windows Defender SmartScreen may display *"Windows protected your PC"*. Click **More info → Run anyway** to start the installer.
3. Choose installation scope (*Current user* — no admin rights required, or *All users*) and select components (*Full*, *Dashboard only*, or *Player only*).

### Licensing & Free 24h Trial
* **Free 24-Hour Trial:** Click *"Try Free for 24h (No Key Required)"* on first launch to test the full functionality. Requires an active internet connection during the 24-hour evaluation period.
* **Full Commercial License:** One license key activates up to **3 workstations** and operates **100% offline** after activation (with self-service seat release to move licenses between PCs).
* To purchase a license key, visit **[halsoft.pl](https://halsoft.pl)** or contact **[kontakt@halsoft.pl](mailto:kontakt@halsoft.pl)**.

---

## 🇵🇱 Polski

### Opis systemu
**Presentation StageDeck** to zestaw dwóch współpracujących aplikacji stworzonych do niezawodnej obsługi prezentacji i multimediów podczas konferencji, szkoleń, gal oraz wydarzeń na żywo:
* **Presentation Dashboard** — konsola reżyserska do zarządzania wydarzeniami, lokalnego podglądu plików, podglądu ekranu scenicznego na żywo oraz sterowania pokazem.
* **Presentation Player** — pełnoekranowa aplikacja sceniczna wyświetlana na projektorze, ekranie LED lub zewnętrznym monitorze.

### Tryby pracy
1. **Tryb sieciowy (2 komputery — LAN / Wi-Fi):** *Dashboard* działa na laptopie realizatora, a *Player* na komputerze podłączonym do rzutnika. Aplikacje wykrywają się automatycznie w sieci lokalnej (port `UDP 9001` oraz `TCP 9000`).
2. **Wbudowany router Wi-Fi (Hotspot):** Możliwość utworzenia bezpośredniej sieci Wi-Fi jednym kliknięciem z poziomu *Dashboardu* w miejscach bez dostępu do lokalnej sieci lub internetu.
3. **Tryb jednego urządzenia (2. ekran):** Obsługa konsoli reżyserskiej oraz pełnoekranowego wyjścia scenicznego z jednego komputera (na drugim, rozszerzonym monitorze).

### Najważniejsze funkcje
* **Obsługiwane formaty:**
  * Prezentacje: `.pptx`, `.ppt` (natywne odtwarzanie przez interfejs COM zainstalowanego programu Microsoft PowerPoint)
  * Dokumenty i grafika: `.pdf`, `.png`, `.jpg`, `.jpeg`, `.webp`
  * Wideo i audio: `.mp4`, `.webm`, `.mov`, `.mkv`, `.m4v`, `.avi`, `.mpg`, `.mpeg`, `.mp3`, `.wav`, `.ogg`, `.m4a`, `.aac`, `.flac`
* **Edycja PowerPoint na żywo:** Otwieranie prezentacji w PowerPoincie bezpośrednio z *Dashboardu* — po zapisaniu zmian (`Ctrl+S`) podgląd oraz plik na komputerze *Playera* aktualizują się automatycznie.
* **Podgląd sceny w czasie rzeczywistym:** Strumień podglądu na żywo z ekranu *Playera*, licznik slajdów i czasu mediów, pauza/wznawianie, zapętlanie oraz automatyczna kolejka odtwarzania.
* **Zdalne audio i własne logo:** Regulacja głośności głównej i wyciszenia komputera *Playera* oraz możliwość ustawienia własnego logo na czarnej planszy oczekiwania.
* **Dwujęzyczny interfejs:** Szybkie przełączanie języka **PL / ENG** w prawym dolnym rogu aplikacji.

### Wymagania systemowe
* **System operacyjny:** Windows 10 lub Windows 11 (64-bit)
* **Środowisko:** Microsoft Edge WebView2 (wbudowane w Windows 11 oraz zaktualizowany Windows 10)
* **Opcjonalnie:** Lokalnie zainstalowany pakiet Microsoft PowerPoint (wymagany do podglądu i odtwarzania plików `.ppt` / `.pptx`)

### Instalacja i pierwsze uruchomienie
1. Pobierz plik **`PresentationStageDeck-Setup-1.0.0.exe`** z zakładki [Releases](https://github.com/halsoft-pl/Presentation-StageDeck/releases/latest).
2. **Komunikat Windows SmartScreen:** Ponieważ plik instalatora nie jest jeszcze podpisany komercyjnym certyfikatem Code Signing, przy pierwszym uruchomieniu system Windows może wyświetlić komunikat *„System Windows ochronił ten komputer”*. Kliknij **Więcej informacji → Uruchom mimo to**.
3. Wybierz tryb instalacji (*Dla bieżącego użytkownika* — bez uprawnień administratora, lub *Dla wszystkich użytkowników*) oraz komponenty (*Pełna instalacja*, *Tylko Dashboard* lub *Tylko Player*).

### Licencjonowanie i bezpłatny test 24h
* **Bezpłatna wersja testowa 24h:** Przy pierwszym uruchomieniu kliknij *„Wypróbuj bezpłatnie przez 24h (bez klucza)”*. Wersja testowa wymaga stałego połączenia z internetem podczas pracy.
* **Pełna licencja komercyjna:** Jeden klucz licencyjny pozwala na aktywację na maksymalnie **3 stanowiskach** i po aktywacji działa **w pełni offline** (z możliwością samodzielnego zwalniania stanowisk z poziomu aplikacji).
* W celu uzyskania pełnego klucza licencyjnego odwiedź **[halsoft.pl](https://halsoft.pl)** lub napisz na **[kontakt@halsoft.pl](mailto:kontakt@halsoft.pl)**.

---

## Legal & Third-Party Notices / Informacje prawne
* End User License Agreement (Polish): [`EULA-PL.txt`](./EULA-PL.txt)
* End User License Agreement (English): [`EULA-ENG.txt`](./EULA-ENG.txt)
* Open-Source Third-Party Notices: [`THIRD-PARTY-NOTICES.txt`](./THIRD-PARTY-NOTICES.txt)
