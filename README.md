# Warcaby Drużynowe

![C++](https://img.shields.io/badge/C%2B%2B-17-blue) ![Qt5](https://img.shields.io/badge/Qt-5-green) ![Linux](https://img.shields.io/badge/OS-Linux-orange)

## Autorzy
Aleks Czarnecki
Paweł Kociucki

**Wieloosobowa gra w warcaby online, w której drużyny graczy wspólnie głosują nad ruchami.** Każda drużyna (białych/czarnych) ma wielu graczy, którzy zbiorowo głosują nad tym, którą bierką ruszyć i w jaki kierunek. Serwer wymusza reguły gry, zarządza głosowaniem i rozpowszechnia stan szachownicy do wszystkich podłączonych klientów.

---

## Spis treści

- [Opis](#opis)
- [Architektura](#architektura)
- [Funkcjonalności](#funkcjonalności)
- [Wymagania](#wymagania)
- [Instalacja i budowanie](#instalacja-i-budowanie)
- [Uruchomienie gry](#uruchomienie-gry)
- [Jak grać](#jak-grać)
- [Reguły gry](#reguły-gry)
- [Protokół komunikacji](#protokół-komunikacji)
- [Struktura projektu](#struktura-projektu)

---

## Opis

**Warcaby Drużynowe** to sieciowa implementacja klasycznej gry w warcaby z unikalnym twist'em: gracze są podzieleni na drużyny (biali i czarni) oraz obserwatorów, a każda drużyna musi **zbiorowo głosować** nad ruchami.

Gra jest zbudowana z użyciem:
- **Serwer**: C++17 z raw TCP socket'ami (bez zewnętrznych bibliotek gry)
- **Klient**: Qt5 z graficznym interfejsem

### Główna idea
Zamiast indywidualnych graczy wykonujących ruchy, drużyny dyskutują i głosują nad najlepszym ruchem. Wszystkie legalne ruchy są wyświetlane, każdy członek drużyny głosuje, a ruch z największą liczbą głosów zostaje wykonany. To dodaje społeczny i strategiczny wymiar do klasycznej gry.

---

## Architektura

### Komponenty

```
warcaby-druzynowe/
├── checkers_server/          # Serwer TCP zarządzający logiką gry
│   ├── main.cpp              # Punkt wejścia serwera z obsługą socket'ów
│   ├── game.{h,cpp}          # Zarządzanie stanem gry (aktualny gracz, zwycięzca)
│   ├── board.{h,cpp}         # Reprezentacja szachownicy i system współrzędnych
│   ├── piece.{h,cpp}         # Klasa bazowa dla wszystkich bierek (abstrakcyjna)
│   ├── pawn.{h,cpp}          # Bierk pionka (ruch do przodu)
│   ├── king.{h,cpp}          # Bierk damki (ruch po diagonali)
│   └── CMakeLists.txt        # Konfiguracja budowania serwera
│
└── checkers_qt_client/       # Klient Qt5 z GUI
    ├── main.cpp              # Punkt wejścia aplikacji
    ├── loginwindow.{h,cpp}   # Okno połączenia z serwerem
    ├── lobbywindow.{h,cpp}   # Lista graczy, wybór roli, gotowość
    ├── gameboardwindow.{h,cpp}# Wyświetlanie szachownicy i interakcja
    ├── movevotingpanel.{h,cpp}# Wyświetlanie głosów i historii ruchów
    ├── networkmanager.{h,cpp} # Zarządzanie socket'ami TCP i protokołem
    ├── checkerpiecebutton.{h,cpp}# Przycisk niestandardowy dla pól szachownicy
    └── CMakeLists.txt        # Konfiguracja budowania klienta
```

### Przepływ komunikacji

```
Klient 1 ──┐
Klient 2 ──┤─── TCP/IP ──→ [Serwer Warcabów] ←─── TCP/IP ──→ Wszyscy klienci
Klient N ──┘
```

Serwer:
1. **Akceptuje wielu klientów** (gracze i obserwatorzy)
2. **Validates ruchy** w stosunku do reguł gry
3. **Agreguje głosy** od członków drużyny
4. **Wykonuje** ruch z największą liczbą głosów
5. **Rozpowszechnia** zaktualizowany stan szachownicy do wszystkich klientów
6. **Zarządza stanem gry** (czya tura, wykrywanie zwycięzcy itp.)

---

## Funkcjonalności

- **Obsługa wielu klientów**: Do 8 graczy + obserwatorzy mogą się podłączyć
- **Głosowanie drużynowe**: Drużyny białych i czarnych wspólnie głosują nad ruchami
- **Standardowe reguły warcabów**: Pionki, damki, zbianie, promocja
- **Walidacja ruchów**: Serwer wymusza wszystkie ograniczenia legalnych ruchów
- **Synchronizacja szachownicy**: Wszyscy klienci widzą ten sam stan szachownicy
- **Gotowość graczy**: Drużyny muszą potwierdzić przed startem gry
- **Odliczanie czasu**: 60-sekundowy timer startu gry
- **Historia/logi ruchów**: Śledzenie wszystkich ruchów i głosów
- **Tryb obserwatora**: Osoby postronne mogą obserwować bez grania
- **Solidny protokół**: Tekstowy protokół TCP z obsługą błędów

---

## Wymagania

### Serwer
- **OS**: Linux (Ubuntu 24.04 LTS lub podobny)
- **Kompilator**: GCC/Clang z obsługą C++17
- **CMake**: 3.10+
- **Zależności**: 
  - SFML 3.0.2 (grafika, automatycznie pobierana przez CMake)

### Klient
- **OS**: Linux (Ubuntu 24.04 LTS lub podobny)
- **Kompilator**: GCC/Clang z obsługą C++17
- **CMake**: 3.5+
- **Qt5**: 5.x z modułami Widgets, Network i SVG
  ```bash
  sudo apt-get install qt5-qmake libqt5core5a libqt5widgets5 libqt5network5 libqt5svg5 libqt5svg5-dev
  ```

---

## Instalacja i budowanie

### Wymagania wstępne

```bash
# Zainstaluj pliki programistyczne Qt5
sudo apt-get update
sudo apt-get install -y \
    qt5-qmake \
    libqt5core5a \
    libqt5widgets5 \
    libqt5network5 \
    libqt5svg5 \
    libqt5svg5-dev \
    libqt5test5 \
    libqt5gui5 \
    build-essential \
    cmake

# Zainstaluj GCC (jeśli go nie masz)
sudo apt-get install -y gcc g++
```

### Budowanie serwera

```bash
cd checkers_server
mkdir build
cd build
cmake ..
make
```

Plik wykonywalny: `checkers_server/build/checkers`

### Budowanie klienta

```bash
cd checkers_qt_client
mkdir build
cd build
cmake ..
make
```

Plik wykonywalny: `checkers_qt_client/build/checkers_qt_client`

---

## Uruchomienie gry

### 1. Startuj serwer (Terminal 1)

```bash
./checkers_server/build/checkers
```

Serwer nasłuchuje na **localhost:7777** domyślnie.

Oczekiwany output:
```
Server started, waiting for clients...
```

### 2. Uruchom instancje klienta (Terminal 2, 3, ...)

```bash
./checkers_qt_client/build/checkers_qt_client
```

Pojawi się okno logowania. Wpisz:
- **Host**: `localhost` (lub IP serwera)
- **Port**: `7777`
- **Nick**: Dowolne unikalne imię gracza
- Kliknij **Połącz**

### 3. Wybierz rolę i dołącz (Okno lobby)

Po połączeniu:
1. Wybierz rolę z rozwijalnej listy:
   - **Obserwator**: Tylko obserwacja
   - **Biały**: Graj dla drużyny białych
   - **Czarny**: Graj dla drużyny czarnych
2. Kliknij **Gotów** gdy potwierdzisz
3. Czekaj aż wszyscy członkowie drużyny będą gotowi
4. Gra rozpoczyna się po 10-sekundowym odliczaniu

### 4. Graj i głosuj (Okno gry)

- **Kliknij bierkami**, aby wybrać i zobaczyć dostępne ruchy
- **Głosuj za preferowanym ruchem** z listy
- Ruch z największą liczbą głosów w twojej drużynie zostaje wykonany
- Zmiana tur między białymi i czarnymi
- Gra się kończy gdy jedna drużyna zostaje wyeliminowana

---

## Jak grać

### Podstawowe kontrolki

| Akcja | Jak |
|--------|-----|
| Połącz się z serwerem | Wpisz hosta, port i nick |
| Wybierz drużynę | Wybierz Biały/Czarny/Obserwator w lobby |
| Gotowość | Kliknij przycisk "Gotów" |
| Wyświetl ruchy | Kliknij na swoją bierkę aby zobaczyć legalne ruchy |
| Głosuj za ruchem | Kliknij żądany ruch w panelu głosowania |
| Anuluj głos | Kliknij przycisk "Anuluj" w panelu głosowania |

### Stany gry

```
PRZYGOTOWANIE → Gracze się łączą, wybierają role
GOTOWOŚĆ      → Gracze gotowi, czekają na odliczanie
GŁOSOWANIE    → Gra aktywna, drużyny głosują nad ruchami
PAUZA         → Między turami/ruchami
```

---

## Reguły gry

### Szachownica i ustawienie

- **Szachownica 8×8** z naprzemiennymi jasnym i ciemnymi polami
- **12 bierek na stronę** początkowo (standardowe warcaby)
- **Tylko ciemne pola są do gry**
- Bierki są identyfikowane przez współrzędne: A1–H8 (np. "a4", "h5")

### Typy bierek

#### Pionek ♟️
- Porusza się **po diagonali do przodu** o jedno pole
- Zbija bierki przeciwnika przeskakując je po diagonali
- Po osiągnięciu przeciwnego końca (rząd 8 dla białych, rząd 1 dla czarnych) **awansuje na damkę**

#### Damka ♚
- Porusza się **po диагонali w każdym kierunku** (do przodu lub do tyłu)
- Może poruszać się na wiele pól w jednym kierunku diagonalnym
- Zbija jak pionek, ale może się poruszać w każdym kierunku diagonalnym

### Reguły ruchu

1. **Obowiązkowe zbijanie**: Jeśli możesz zbić bierkę przeciwnika, musisz to zrobić
2. **Wielokrotne zbijania**: Jeśli bierk a może zbić kolejną bierkę po poprzednim zbityiu, musi to zrobić
3. **Kierunek**: 
   - Pionki poruszają się/zbijają tylko w kierunku przeciwnika
   - Damki poruszają się/zbijają w każdym kierunku diagonalnym

### Warunek wygranej

Drużyna wygrywa gdy przeciwnik **nie ma już bierek** lub **nie ma dostępnych legalnych ruchów**.

---

## Protokół komunikacji

Klient i serwer komunikują się przez **socket'y TCP** używając tekstowego protokołu (wiadomości kończą się `\n`).

### Faza połączenia

| Klient → Serwer | Serwer → Klient | Znaczenie |
|---|---|---|
| `NICK <name>` | `NICK OK\n` | Nick klienta zaakceptowany |
| | `NICK TAKEN\n` | Nick już używany |
| `ROLE <role>` | `ROLE OK\n` | Rola zaakceptowana (white/black/observer) |
| `JOIN\n` | `WELCOME\n` | Dołącz do lobby gry |

### Faza lobby

| Wiadomość | Kierunek | Cel |
|---|---|---|
| `R\n` | Klient → Serwer | Oznacz jako gotowy |
| `UNREADY\n` | Klient → Serwer | Oznacz jako niegotowy |
| `PLAYERS-<total>-<ready>\n` | Serwer → Klient | Aktualizacja liczby graczy |
| `PLAYERLIST-<list>\n` | Serwer → Klient | Aktualizacja listy graczy |
| `GAME START\n` | Serwer → Klient | Gra się rozpoczyna (odliczanie zakończone) |

### Faza gry

| Wiadomość | Kierunek | Cel |
|---|---|---|
| `BOARD-<white_pieces>-<black_pieces>\n` | Serwer → Klient | Stan szachownicy (bierki/pozycje) |
| `VOTE <move>\n` | Klient → Serwer | Oddaj głos za ruchem (format: `m-src-dst`) |
| `VOTE OK\n` | Serwer → Klient | Głos zaakceptowany |
| `INVALID\n` | Serwer → Klient | Niepoprawny ruch |
| `GAME OVER <winner>\n` | Serwer → Klient | Gra się skończyła (zwycięzca: white/black) |

---

## Struktura projektu

### Kluczowe pliki

**Serwer (checkers_server/)**
- `main.cpp` (1429 linii): Główna pętla serwera, obsługa socket'ów, logika gry, system głosowania
- `game.{h,cpp}`: Stan gry (aktualny gracz, zwycięzca, flaga końca gry)
- `board.{h,cpp}`: Reprezentacja szachownicy i konwersja współrzędnych
- `piece.{h,cpp}`: Abstrakcyjna klasa bazowa dla wszystkich bierek
- `pawn.{h,cpp}`: Logika ruchu pionka i walidacja
- `king.{h,cpp}`: Logika ruchu damki (wielopolowa diagonalnie)

**Klient (checkers_qt_client/)**
- `main.cpp`: Punkt wejścia aplikacji Qt
- `loginwindow.{h,cpp}`: Dialog połączenia z serwerem
- `lobbywindow.{h,cpp}`: Lista graczy, wybór roli, gotowość
- `gameboardwindow.{h,cpp}`: Interfejs szachownicy 8×8, wyświetlanie bierek, głosowanie
- `networkmanager.{h,cpp}`: Zarządzanie socket'ami TCP i obsługa protokołu
- `movevotingpanel.{h,cpp}`: Wybór głosu i wyświetlanie historii ruchów
- `checkerpiecebutton.{h,cpp}`: Niestandardowy QPushButton dla pól szachownicy z renderowaniem bierek

### Statystyki kodu

- **Serwer**: ~2000+ linii C++
- **Klient**: ~1500+ linii C++/Qt
- **Razem**: ~3500+ linii kodu

---

## Highlights techniczne

### Implementacja serwera
- **Asynchroniczna obsługa socket'ów** z `poll()` dla wielu klientów
- **Agregacja głosów** używając unordered_map
- **Walidacja ruchów** dla pionków i damek z detekcją zbijania
- **Śledzenie stanu graczy** (gotowość, kolor, nick, status obserwatora)
- **System współrzędnych**: Kolumny A–H (lewo-prawo), wiersze 1–8 (dół-góra)

### Implementacja klienta
- **Qt5 signals/slots** dla asynchronicznych zdarzeń sieciowych
- **Niestandardowy QPushButton** dla pól szachownicy z podświetleniem wizualnym
- **Synchronizacja szachownicy w czasie rzeczywistym** przez TCP updates
- **Panel głosowania** pokazujący dostępne ruchy i liczniki głosów
- **Lista graczy** zorganizowana po kolorze drużyny

---

## Przykłady

### Przykładowa sesja gry

1. **Terminal 1**: Startuj serwer
   ```bash
   $ ./checkers_server/build/checkers
   Server started, waiting for clients...
   ```

2. **Terminal 2**: Startuj klienta #1 (Gracz drużyny białych)
   ```bash
   $ ./checkers_qt_client/build/checkers_qt_client
   # Logowanie: host=localhost, port=7777, nick="Alicja"
   # Rola: Biały → Gotów
   ```

3. **Terminal 3**: Startuj klienta #2 (Gracz drużyny białych)
   ```bash
   $ ./checkers_qt_client/build/checkers_qt_client
   # Logowanie: host=localhost, port=7777, nick="Bolesław"
   # Rola: Biały → Gotów
   ```

4. **Terminal 4**: Startuj klienta #3 (Gracz drużyny czarnych)
   ```bash
   $ ./checkers_qt_client/build/checkers_qt_client
   # Logowanie: host=localhost, port=7777, nick="Czesław"
   # Rola: Czarny → Gotów
   ```

5. **Wynik**: Gra się rozpoczyna, obie drużyny widzą szachownicę i głosują nad ruchami

---

## Rozwiązywanie problemów

| Problem | Rozwiązanie |
|---------|----------|
| "Connection refused" | Upewnij się że serwer działa (`./checkers`) |
| "NICK TAKEN" | Wybierz inne imię gracza |
| "Qt5 libraries not found" | Zainstaluj: `sudo apt-get install libqt5-dev` |
| "CMake not found" | Zainstaluj: `sudo apt-get install cmake` |
| Serwer się zawala na ruchu | Sprawdź stan szachownicy; weryfikuj walidację legalnych ruchów |

---

## Przyszłe ulepszenia

- [ ] Konfigurowalny port serwera i max graczy
- [ ] Trwałe logi gier (baza danych)
- [ ] System ratingu Elo dla drużyn
- [ ] Funkcjonalność powtórki
- [ ] Klient webowy (obsługa WebSocket)
- [ ] Obsługa Windows/macOS
- [ ] Testy jednostkowe dla walidacji ruchów
- [ ] Internacjonalizacja (i18n)

---

## Notatki

- **Format współrzędnych**: Pozycje używają notacji літера-liczba (a1-h8)
- **Format ruchu**: `m-źródło-cel` (np. `m-e2-c4`)
- **Punktowanie**: Głos z największą liczbą głosów wygrywa; remisy → brak głosu (możliwy bug)
- **Wydajność**: Obsługuje comfortowo 8+ jednoczesnych klientów na nowoczesnym Hardware

---