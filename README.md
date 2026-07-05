# 🎮 HEROES CONQUEST - MARGONEM EDITION
## Gra Strategiczna Turowa dla 4 Graczy (Hotseat)

---

## 📋 SPECYFIKACJA PROJEKTU

### 🎯 Cel Gry
Zbuduj imperium, rekrutuj armie, zdobywaj artefakty i pokonaj rywali w turowej grze strategicznej łączącej **Margonem** z **Heroes 3** z nowatorskim systemem hotseat dla do 4 graczy.

### 🎮 Cechy Główne
- **Hotseat Multiplayer** - do 4 graczy na jednym komputerze
- **Gigantyczne mapy** - maksymalnie rozbudowane terytoria
- **8 Bohaterów per Gracz** + nieograniczeni towarysze
- **Setki outfitów postaci** z systemem łączenia frakcji
- **Dynamiczne siedliska** z legalarnymi potworami
- **System surowców** - 20+ rodzajów do rozwinięcia
- **Artefakty & Legendarne Przedmioty** - tysiące kombinacji
- **Magia** - 50+ zaklęć z kategoriami
- **Umiejętności Bohaterów** - unikalne dla każdej klasy
- **Autogenerator Map** z terytoriami dla osadników
- **Wozy Teleportujące, Portale, Monolity, Podziemia**
- **Pełne zaciemnienie mapy** - odblokowanie przez bohaterów

---

## 🏗️ ARCHITEKTURA PROJEKTU

```
heroes-conquest/
├── docs/
│   ├── GDD.md                    # Game Design Document
│   ├── MECHANICS.md              # Szczegółowe mechaniki
│   ├── BALANCE.md                # Spreadsheet balansu
│   └── LORE.md                   # Lore świata
│
├── src/
│   ├── core/
│   │   ├── game.py               # Główna pętla gry
│   │   ├── map_generator.py      # Autogenerator map
│   │   ├── turn_system.py        # System tur hotseat
│   │   └── events.py             # System eventów
│   │
│   ├── entities/
│   │   ├── hero.py               # Bohaterowie
│   │   ├── unit.py               # Jednostki
│   │   ├── army.py               # System armii
│   │   ├── castle.py             # Zamki
│   │   ├── settlement.py         # Siedliska
│   │   └── creature.py           # Potwory
│   │
│   ├── systems/
│   │   ├── combat.py             # System walki
│   │   ├── magic.py              # System magii
│   │   ├── resources.py          # System surowców
│   │   ├── artifacts.py          # System artefaktów
│   │   ├── character_customization.py  # Outfity
│   │   ├── skills.py             # Umiejętności
│   │   ├── specialties.py        # Specjalizacje
│   │   └── leveling.py           # Wieże doświadczenia
│   │
│   ├── data/
│   │   ├── heroes.json           # Dane bohaterów
│   │   ├── creatures.json        # Dane stworów
│   │   ├── spells.json           # Zaklęcia
│   │   ├── items.json            # Przedmioty
│   │   ├── artifacts.json        # Artefakty
│   │   ├── outfits.json          # Outfity postaci
│   │   ├── resources.json        # Surowce
│   │   ├── castles.json          # Zamki
│   │   └── settlements.json      # Siedliska
│   │
│   ├── ui/
│   │   ├── renderer.py           # System renderowania
│   │   ├── menu.py               # Menu główne
│   │   ├── hud.py                # HUD gry
│   │   ├── dialogs.py            # Okna dialogowe
│   │   └── screens.py            # Ekrany gry
│   │
│   └── utils/
│       ├── pathfinding.py        # A* pathfinding
│       ├── math_utils.py         # Obliczenia
│       └── constants.py          # Stałe
│
├── assets/
│   ├── graphics/
│   │   ├── heroes/               # Grafiki bohaterów
│   │   ├── creatures/            # Grafiki stworów
│   │   ├── spells/               # Efekty zaklęć
│   │   ├── tiles/                # Tekstury mapy
│   │   ├── ui/                   # Elementy UI
│   │   └── outfits/              # Części ubrań
│   │
│   ├── sounds/
│   │   ├── effects/              # Efekty dźwiękowe
│   │   ├── music/                # Muzyka
│   │   └── voices/               # Głosy bohaterów
│   │
│   └── data/
│       └── databases/            # Bazy danych
│
├── tests/
│   ├── test_combat.py
│   ├── test_map_gen.py
│   ├── test_magic.py
│   └── test_balance.py
│
├── config/
│   ├── game_config.json          # Konfiguracja gry
│   ├── difficulty.json           # Trudności
│   └── balance.json              # Wartości balansu
│
├── requirements.txt              # Zależności Python
├── main.py                       # Punkt wejścia
└── .gitignore
```

---

## 🎲 GŁÓWNE SYSTEMY

### 1️⃣ SYSTEM BOHATERÓW
- **12 Klas** (Rycerz, Łucznik, Mag, Paladyn, itd.)
- **8 Bohaterów per Gracz** (+ nieograniczeni towarysze)
- **4 Specjalizacje per Klasa** (unikalne umiejętności)
- **Systemy Růstu**: Wieże Doświadczenia, Obozy Uchodźców
- **200+ Outfitów per Bohater** - kombinacje ubrań, broni, hełmów

### 2️⃣ SYSTEM SIEDLISK & ZAMKÓW
- **20+ Typów Siedlisk** (od Elitów do Tytanów)
- **10+ Typów Zamków** (jedna per frakcja)
- **Dynamiczne Ulepszenia** (drogi, forty, osady)
- **Robotnicy & Kopalnicy** - budowa i eksploracja
- **Obozy Uchodźców** - rekrutacja obcych jednostek

### 3️⃣ SYSTEM SUROWCÓW
- **20+ Rodzajów Surowców**
  - Złoto, Drewno, Rudy, Kamienie
  - Zioła, Alchemiczne Składniki
  - Runiczne Materiały
  - Zw...roli magiczny
  - itd.

- **Różne Wymagania per Siedlisko**
- **Dynamiczne Ceny** na rynku

### 4️⃣ SYSTEM ARMII
- **Dziesiątki Typów Stworów** (4 poziomu każdy)
- **Elite & Elite2** dla każdego
- **System Przywdziania Artefaktów** - uzbrojenie jednostek
- **Taktyka Ustawienia** - pozycje w bitwie
- **Morale & Doświadczenie** jednostek

### 5️⃣ SYSTEM MAGII
- **50+ Zaklęć** w kategoriach:
  - Magia Ognia (20 zaklęć)
  - Magia Lodu (20 zaklęć)
  - Magia Świata (15 zaklęć)
  - Nekromancja (15 zaklęć)
  - itd.

- **Specjaliści Magii** - bonusy per kategoria
- **Punkty Magiczne** - system many

### 6️⃣ SYSTEM ARTEFAKTÓW
- **1000+ Artefaktów**
  - Legendarne Przedmioty
  - Artefakty Specjalne
  - Zwykłe Przedmioty
- **Zdolności Pasywne** na każdym
- **System Łączenia** - crafting przedmiotów
- **Rzadkość** - od Zwykłych do Mitycznych

### 7️⃣ MAPA & EKSPLORACJA
- **Autogenerator Map** (wielkość maksymalna)
- **Ukrycia Skarbów** z rzadkimi przedmiotami
- **Monolity & Portale** - teleportacja
- **Przejścia do Podziemi** - nowe terytoria
- **Wieże Strażnicze** - widoczność mapy
- **Częściowe Zaciemnienie** - odkrywanie przez bohaterów

### 8️⃣ SYSTEM OBOZU & LOGISTYKI
- **Ogromna Torba Ekwipunku** - przechowywanie zdobyczy
- **Rozdział Przedmiotów** - między bohaterami i armią
- **Caravanseraje** - składownice na mapie
- **System Transportu** - przewozy towarów

### 9️⃣ SYSTEM HOTSEAT
- **Turowy Gameplay** - każdy gracz 1 tura
- **Do 4 Graczy** - na jednym komputerze
- **Automatyczne Zapisy** - po każdej turze
- **Chat Graczów** - komunikacja w grze
- **Ranking Realtime** - punkty, złoto, armia

### 🔟 SYSTEM EKONOMII
- **Dynamiczne Ceny** - podaż/popyt
- **Podatki & Dochody** - per siedlisko
- **Targi & Wymiana** - między graczami
- **Złoto** - główna waluta
- **Bankructwo** - konsekwencje

---

## 📊 ILOŚCI ZAWARTOŚCI

| Element | Ilość |
|---------|-------|
| Klas Bohaterów | 12 |
| Specjalizacji per Klasa | 4 |
| Outfitów per Bohater | 200+ |
| Typów Siedlisk | 20+ |
| Typów Zamków | 10+ |
| Rodzajów Stworów | 50+ |
| Zaklęć | 50+ |
| Artefaktów | 1000+ |
| Surowców | 20+ |
| Umiejętności Bohaterów | 100+ |
| Specjalnych Eventów | 50+ |
| Maksymalny Rozmiar Mapy | 256x256 (65k pól) |

---

## 🛠️ TECHNOLOGIA

- **Język:** Python 3.10+
- **Engine Grafiki:** Pygame/Pyglet
- **Baza Danych:** SQLite/JSON
- **Architektura:** MVC + Event-Driven
- **Wersjonowanie:** Git
- **Testowanie:** Pytest

---

## 📅 PLAN ROZWOJU

### **ETAP 1: CORE ENGINE** (Tydzień 1)
- [x] Inicjalizacja projektu
- [ ] Pętla główna gry
- [ ] System turnów hotseat
- [ ] Podstawowe UI

### **ETAP 2: MAPA & EKSPLORACJA** (Tydzień 1-2)
- [ ] Autogenerator map
- [ ] Rendering mapy
- [ ] System zaciemnienia
- [ ] Poruszanie się

### **ETAP 3: BOHATEROWIE & ARMIA** (Tydzień 2-3)
- [ ] System bohaterów
- [ ] Rekrutacja jednostek
- [ ] System outfitów
- [ ] Umiejętności

### **ETAP 4: ZAKLĘCIA & MAGIA** (Tydzień 3-4)
- [ ] 50+ zaklęć
- [ ] System many
- [ ] Specjaliści magii
- [ ] Efekty wizualne

### **ETAP 5: ARTEFAKTY & PRZEDMIOTY** (Tydzień 4-5)
- [ ] 1000+ artefaktów
- [ ] System łączenia
- [ ] Raryfikacja
- [ ] Ekwipunek

### **ETAP 6: WALKA & BALANS** (Tydzień 5-6)
- [ ] Silnik walki
- [ ] Taktyka
- [ ] Balansowanie
- [ ] AI

### **ETAP 7: POLISHING** (Tydzień 6+)
- [ ] Optymalizacja
- [ ] Bugfixy
- [ ] Savoir-faire
- [ ] Gameplay tweaking

---

## 🎨 INSPIRACJA GRAFICZNA

- **Margon** - styl grafiki, UI, animacje
- **Heroes 3** - interfejs, system walki, siedliska
- **Civilization** - mapa, eksploracja, ekonomia
- **Diablo** - system przedmiotów, rzadkość

---

## 📝 LICENCJA

Projekt na potrzeby edukacyjne i zabawy.

---

**Źródło Inspiracji:**
- margoworld.pl
- Forum Margonema
- Heroes 3 Official Guides
- Civilization Series

---

**Autor:** Git7311520 / Copilot
**Data Startu:** 2026-07-05
**Status:** 🚀 W PEŁNYM ROZWOJU

