# Nożyce demograficzno-kadrowe w polskiej oświacie

**Pytanie badawcze:** Jak rozchodzą się dwie linie polskiej edukacji — malejąca
liczba uczniów (niż demograficzny) i starzejąca się kadra nauczycielska — i co
się dzieje, gdy oficjalne dane w kilku miejscach *łamią się* wskutek reformy
oświatowej 2017–2019?

> Projekt portfolio z zakresu analizy danych. Cały pipeline — od pozyskania
> surowych danych z publicznych źródeł, przez czyszczenie i walidację, po
> wizualizację, mapy i warstwę SQL — jest odtwarzalny z poziomu tego
> repozytorium. Bliźniaczy do wcześniejszego
> [`health-crisis-pl`](https://github.com/kamil-gorka/health-crisis-pl):
> ten sam motyw „dlaczego czyszczenie danych zmienia wniosek".

---

## Najważniejsze wnioski (TL;DR)

1. **Kadra się starzeje jednoznacznie.** Udział nauczycieli 50+ w szkołach
   podstawowych wzrósł z **23,1% (2013) do 43,6% (2024)** — niemal podwojenie.
   To trend odporny na złamania w danych (udział procentowy nie zależy od
   klasyfikacji), więc najpewniejszy filar strony podażowej.
2. **Rdzeń projektu to dwa złamania metodologiczne, nie same trendy.** Jedna
   reforma (likwidacja gimnazjów, wydłużenie liceum, reklasyfikacja ISCED)
   zostawiła ślad w *każdej* serii. Największy: liczba nauczycieli podstawówek
   wg Eurostatu spada z **253 tys. (2019) do 135 tys. (2020)** — spadek −46,5%
   w rok, fizycznie niemożliwy jako realna zmiana kadry. To artefakt
   klasyfikacyjny, potwierdzony niezależnie danymi GUS BDL (te same lata:
   **+0,9%**, bez zapaści).
3. **Napięcie nożyc różni się regionalnie.** Obciążenie kadry (uczniowie na
   etat nauczyciela podstawówki) jest najwyższe w województwach dolnośląskim
   i lubuskim (**23,6**), najniższe w podkarpackim (**19,3**) — rozpiętość
   ~4,3 ucznia na etat między skrajnymi regionami.
4. **Polski problem to tempo, nie poziom.** Na tle UE-27 Polska nie ma
   najstarszej kadry (przodują Włochy ~58%, Litwa, Portugalia), ale jej udział
   50+ rośnie stromo — startuje poniżej mediany UE i przecina ją ok. 2020.

---

## Kluczowe wyniki

**Dlaczego czyszczenie danych ma znaczenie** — ten sam wskaźnik, dwie różne
liczby, w zależności od tego, czy uwzględni się reklasyfikację ISCED z 2020:

![Wariant C: surowa liczba nauczycieli ED1 z artefaktem obok spójnego agregatu ED1+ED2-4](figures/fig02_wariant_C_kadra.png)

*Surowa seria ED1 (Eurostat) załamuje się w 2020 o −46,5% — ale to przesunięcie
klas 7–8 z ISCED 1 do ISCED 2, nie realna zapaść. Spójny agregat ED1+ED2-4
zmienia się łagodnie. Pokazujemy obie serie obok siebie zamiast rekonstruować
jedną „wygładzoną" linię.*

**Główne nożyce** — podaż kadry vs popyt uczniowski, znormalizowane do wspólnej
bazy, z jawnie oznaczonym oknem reformy:

![Nożyce demograficzno-kadrowe: podaż nauczycieli vs popyt uczniów LO, indeks 2013=100](figures/fig01_scissors_kadra_vs_uczniowie.png)

*Do 2018 obie linie schodzą w dół. Po 2019 popyt LO wystrzeliwuje sztucznie —
to reforma (wydłużenie cyklu + podwójny rocznik 2023, ~904 tys. uczniów), nie
realne odbicie demograficzne. Okno reformy zacieniowane.*

**Walidacja krzyżowa** — dowód, że urwisko kadry to artefakt, nie realność:

![Walidacja krzyżowa BDL vs Eurostat, indeks 2019=100](figures/fig03_walidacja_bdl_vs_eurostat.png)

*Dwa niezależne źródła. GUS BDL (realne etaty) trzyma poziom (+0,9% w 2020),
Eurostat ED1 się zapada (−46,5%). Gdyby zapaść była realna, oba źródła spadłyby
razem — rozjazd potwierdza artefakt.*

**Zróżnicowanie regionalne** — napięcie nożyc wg województw:

![Mapa napięcia nożyc: uczniowie na etat nauczyciela podstawówki wg województw](figures/fig09_mapa_napiecie_nozyc.png)

*Najwyższe obciążenie kadry w dolnośląskim i lubuskim (23,6 ucznia na etat),
najniższe w podkarpackim i lubelskim. Wskaźnik normalizuje wielkość
województwa, więc uwidacznia różnice niewidoczne w liczbach bezwzględnych.*

---

## Warstwa SQL

Oprócz analizy w pandas projekt zawiera notebook `05_sql_analysis.ipynb`, który
odtwarza kluczowe wyniki **w czystym SQL** na bazie SQLite
(`data/processed/education_crisis.db`). Służy to dwóm celom: pokazaniu warsztatu
SQL i **niezależnej weryfikacji** liczb z notebooków `02`–`04`.

Notebook buduje bazę z sześciu tabel (`kadra`, `cmp_zrodel`, `uczniowie_lo`,
`kadra_50plus`, `ratio`, `wojewodztwa`) i uruchamia pięć zapytań od CTE po
funkcje okna (`LAG`, `FIRST_VALUE`/`LAST_VALUE`, `RANK`, `ROW_NUMBER`, `NTILE`).
Każde zapytanie odtwarza konkretną liczbę projektu, zwalidowaną asercją:

| Zapytanie | Technika SQL | Odtwarza |
|---|---|---|
| A — artefakt ISCED | `LAG` (window) | ED1 −46,5% w 2020 vs agregat −11,7% |
| B — walidacja źródeł | CTE + pivot `CASE` | BDL +0,9% vs Eurostat −46,5% (2019→2020) |
| C — starzenie kadry | `FIRST_VALUE`/`LAST_VALUE` | ED1 50+: 23,1% → 43,6% (+20,5 p.p.) |
| D — okno spójne LO | `LAG` + filtr reżimu | czysty niż −29,4% (2010–2018) |
| E — ranking województw | `RANK` + `ROW_NUMBER` + `NTILE` | napięcie regionalne, 16 województw |

Zapytanie E pokazuje przy okazji różnicę między `RANK` (remisy dostają tę samą
pozycję, kolejna przeskakiwana) a `ROW_NUMBER` (ciągła numeracja 1–16) — trzy
pary województw są ex aequo. Baza jest samodzielnym plikiem — można ją otworzyć
w DB Browser for SQLite lub DBeaver i powtórzyć analizy bez Pythona.

---

## Struktura repozytorium

```
education-crisis-pl/
├── README.md                        # to, co czytasz
├── requirements.txt                 # zależności (pip); geopandas opcjonalny
├── data/
│   ├── raw/                         # surowe źródła (część pobierana ręcznie)
│   │   ├── estat_educ_uoe_perp01_tsv.gz   # Eurostat: liczby nauczycieli
│   │   ├── estat_educ_uoe_perp04_tsv.gz   # Eurostat: wskaźnik uczniowie/nauczyciel
│   │   ├── estat_educ_uoe_perd01_tsv.gz   # Eurostat: rozkład wieku nauczycieli
│   │   ├── Szkoly_2025.xlsx               # SIO (dane.gov.pl): placówki + uczniowie
│   │   ├── bdl_naucz_podstawowe.csv       # GUS BDL: nauczyciele etaty (podstawówki)
│   │   ├── bdl_naucz_branzowe.csv         # GUS BDL: nauczyciele etaty (branżowe)
│   │   ├── bdl_ogolnoksztalcace_ucz.csv   # GUS BDL: uczniowie LO
│   │   └── wojewodztwa.geojson            # granice województw (pole JPT_NAZWA_)
│   ├── processed/                   # dane po czyszczeniu + baza SQLite
│   └── processed/education_crisis.db      # baza budowana przez notebook 05
├── notebooks/
│   ├── 01_data_acquisition.ipynb    # pozyskanie: Eurostat + SIO + BDL
│   ├── 01b_bdl_integration.ipynb    # integracja warstwy regionalnej BDL
│   ├── 02_cleaning_validation.ipynb # czyszczenie, obsługa obu złamań (Wariant A/C)
│   ├── 03_analysis_charts.ipynb     # wykresy nożyc + benchmark UE (figures/)
│   ├── 04_geospatial.ipynb          # mapy wojewódzkie (geopandas)
│   └── 05_sql_analysis.ipynb        # warstwa SQL (SQLite) — weryfikacja wyników
└── figures/                         # wyeksportowane wykresy i mapy (PNG)
```

## Źródła danych

Wszystkie źródła są publiczne i darmowe.

| Źródło | Rola w projekcie | Dostęp |
|---|---|---|
| **Eurostat** (`educ_uoe_perp01`) | Liczba nauczycieli wg ISCED — rdzeń kadrowy + break | TSV (pobranie) |
| **Eurostat** (`educ_uoe_perd01`) | Udział nauczycieli 50+ — starzenie kadry, benchmark UE | TSV (pobranie) |
| **Eurostat** (`educ_uoe_perp04`) | Wskaźnik uczniowie/nauczyciel (ISCED 1–3) | TSV (pobranie) |
| **SIO / dane.gov.pl** (`Szkoly_2025.xlsx`) | Uczniowie i placówki wg województw — warstwa regionalna | XLSX (pobranie) |
| **GUS BDL** | Nauczyciele (etaty) i uczniowie LO wg województw; walidacja krzyżowa | CSV (pobranie) |
| **GUGiK / PRG** (`wojewodztwa.geojson`) | Granice województw do map | GeoJSON |

> **Uwaga o dwóch źródłach kadry:** liczby nauczycieli pochodzą równolegle
> z Eurostatu (klasyfikacja ISCED) i z GUS BDL (etaty). To celowe — rozjazd
> między nimi w 2020 roku jest właśnie *dowodem* artefaktu klasyfikacyjnego
> (Eurostat przenosi klasy 7–8 z ISCED 1 do ISCED 2, GUS trzyma je w „szkole
> podstawowej"). Szczegóły w `notebooks/02_cleaning_validation.ipynb`.

## Jak uruchomić

Projekt korzysta ze środowiska **conda** (wymagana Anaconda lub Miniconda).

```bash
git clone https://github.com/kamil-gorka/education-crisis-pl
cd education-crisis-pl

# 1. Utwórz i aktywuj środowisko
conda create -n education-crisis python=3.12
conda activate education-crisis

# 2. Zainstaluj zależności
pip install -r requirements.txt

# 3. (opcjonalnie) geopandas do map w notebooku 04 — TYLKO przez conda-forge
#    Na Windowsie pip wysypuje się na zależnościach GDAL.
conda install -c conda-forge geopandas mapclassify

# 4. Uruchom JupyterLab
jupyter lab
```

Notebooki uruchamiaj w kolejności `01` → `05`. Notebooki `01`/`01b` pozyskują
i integrują dane do `data/processed/`; `02` czyści i waliduje; `03` generuje
wykresy do `figures/`; `04` tworzy mapy (wymaga geopandas); `05` buduje bazę
SQLite i weryfikuje liczby.

> **Uwaga:** notebooki muszą działać w aktywnym środowisku `education-crisis`,
> nie w `base`. Notebooki `01`–`03` i `05` wymagają tylko pandas/numpy/
> matplotlib (+ `sqlite3` z biblioteki standardowej); geopandas jest potrzebny
> **wyłącznie** do map w `04`.

## Metodologia

1. **Pozyskanie** — dane Eurostatu (TSV), SIO (XLSX) i GUS BDL (CSV) pobierane
   raz wg instrukcji; warstwa krajowa (Eurostat + BDL) oddzielona od
   regionalnej (BDL + SIO).
2. **Czyszczenie i walidacja** — jawna, symetryczna obsługa dwóch złamań
   metodologicznych (patrz niżej), walidacja krzyżowa między źródłami,
   annotacja flag Eurostatu.
3. **Analiza** — nożyce popyt/podaż, Wariant C dla kadry, trend starzenia,
   benchmark UE-27.
4. **Wizualizacja** — kilka przemyślanych wykresów i map zamiast wielu
   przypadkowych; spójna paleta w całym projekcie.
5. **Weryfikacja w SQL** — kluczowe wyniki odtworzone niezależnie w SQLite
   (notebook `05`), co potwierdza spójność analizy.

## Ograniczenia i granice zakresu

- **Świadome granice zakresu.** Nie dobieramy każdego typu szkoły osobno z BDL
  (technika, policealne) — BDL nie wystawia ich jako jednorodnych cech, a
  sklejanie niejednorodnych definicji dałoby ryzyko błędu bez proporcjonalnej
  wartości. Podobnie OECD/PISA odpuszczono na tej iteracji (warstwa
  uzupełniająca, nie rdzeń nożyc).
- **Udział 50+ tylko krajowo/UE.** BDL wojewódzki nie zawiera rozbicia
  wiekowego nauczycieli, więc udziału 50+ **nie da się** policzyć regionalnie
  z dostępnych danych. Mapy pokazują to, co jest realnie dostępne per
  województwo (uczniowie, etaty, wskaźnik); starzenie 50+ zostaje warstwą
  krajową. To uczciwa granica, nie luka.
- **Wskaźnik napięcia to proxy.** Na mapie napięcia licznik (uczniowie) obejmuje
  wszystkie typy szkół (SIO), mianownik (etaty) tylko podstawówki (BDL) — to
  proxy obciążenia regionalnego, nie ścisły wskaźnik ISCED. Ścisły wskaźnik
  uczniowie/nauczyciel jest w warstwie krajowej (Eurostat `perp04`).
- **Różne jednostki.** Nauczyciele Eurostatu w osobach, BDL w etatach (FTE);
  uczniowie w osobach. Porównania między źródłami dotyczą *kształtu trajektorii*,
  nie poziomów.

## ⚠️ Uwaga metodologiczna: dwa złamania w danych

Reforma oświatowa 2017–2019 (likwidacja gimnazjów, wydłużenie liceum z 3 do
4 lat, przeniesienie klas 7–8 do szkół podstawowych) zostawiła ślad w wielu
seriach. Projekt identyfikuje i jawnie obsługuje **dwa złamania**:

### Złamanie #1 — kadra (reklasyfikacja ISCED)

Liczba nauczycieli szkół podstawowych wg Eurostatu (ISCED 1) spada z **253 077
(2019) do 135 357 (2020)** — −46,5% w rok. To **nie** realna zapaść kadry:

- **Przesunięcie klasyfikacyjne** — klasy 7–8 przechodzą z ISCED 1 do ISCED 2.
  Lustrzany skok w górę widać w ED2-4; spójny agregat ED1+ED2-4 zmienia się
  łagodnie (−11,7%, głównie niż).
- **Potwierdzenie niezależnym źródłem** — GUS BDL (etaty) trzyma klasy 7–8
  w „szkole podstawowej", więc jego krajowa suma **nie ma zapaści 2020**
  (+0,9%), stabilizuje się ~264 tys. Ta sama rzeczywistość, dwie różne liczby.

**Obsługa (Wariant C):** pokazujemy serię surową ED1 *obok* spójnego agregatu
ED1+ED2-4, zamiast rekonstruować jedną wygładzoną linię — bo rekonstrukcja
wymagałaby założeń o wielkości korekty, których nie da się obronić.

### Złamanie #2 — uczniowie LO (podwójny rocznik)

Uczniowie liceów ogólnokształcących spadają monotonicznie **852 773 (2010) →
601 720 (2018)** (czysty niż, −29,4%), po czym seria skacze do **904 480
(2023)**. To **nie** odbicie demograficzne, tylko podwójny rocznik: wydłużenie
liceum + likwidacja gimnazjów nałożyły dwa roczniki jednocześnie.

**Obsługa (Wariant A):** ten sam aparat co dla kadry — jawny znacznik roku
złamania (`status_zlamania`) + wydzielone **okno spójne** (czysty niż
2010–2018) jako czysta linia popytu. Skok 2023 oznaczony, nie ukryty.

**Meta-wniosek projektu:** projekt o nożycach staje się studium tego, jak jedna
reforma zaburza odczyt wielu wskaźników naraz — i jak honestnie to obsłużyć
zamiast chować. To ten sam motyw co w `health-crisis-pl` (tam: break 2019
w danych o lekarzach).

## Licencja

Kod: MIT. Dane pozostają własnością odpowiednich instytucji (Eurostat, GUS,
dane.gov.pl/SIO, GUGiK) i podlegają ich warunkom licencyjnym.

---

## Autor

**Kamil Górka** · [LinkedIn](https://www.linkedin.com/in/kamil-g%C3%B3rka-505636252) · [GitHub](https://github.com/kamil-gorka)

*Projekt portfolio — analiza danych.*
