# HyperQuant — historia taśmy i arkusza

Gałąź `history` repo danych: nagranie publicznych kanałów Hyperliquid (trades, l2Book, activeAssetCtx) przez rejestrator
skanera [HyperQuant](https://github.com/rdemb/HyperQuant) (katalog backend/). API Hyperliquid nie udostępnia historii taśmy
ani arkusza — bez nagrania wykres miałby footprint, Deltę, CVD i mapę ciepła dopiero od otwarcia strony.

- `index.json` — spis: godziny z plikiem godzinowym i części 5-minutowe bieżącej godziny dla każdego rynku.
- `<RYNEK>/<RRRR-MM-DD>/<GG>.trades.json.gz` — taśma godziny (JSON w gzip): czas i tid różnicowo, cena, wielkość, strona
  agresora (B/A), numery zlecenia agresora, biorcy i makera w obrębie doby UTC (`idScope: "day"`; nowa doba od 0; brak pola
  albo `"hour"` — w obrębie godziny: plik sprzed numeracji dobowej albo scalony z takim), indeksy transakcji z hashem
  zerowym (`z`, m.in. podzlecenia TWAP; brak kolumny — plik sprzed jej wprowadzenia); kontekst minutowy (OI, finansowanie,
  mark); pokrycie.
- `<RYNEK>/<RRRR-MM-DD>/<GG>.book.json.gz` — migawki arkusza (co ok. 5 s, 20 poziomów na stronę: cena, wielkość, liczba
  zleceń) w agregacji bliskiej (~2 pb ceny) i dalekiej (10 × większy krok), dla BTC także bez agregacji (migawka z piątym
  elementem 1); pokrycie.
- `<GG>-<MM>.*.json.gz` — części 5-minutowe godziny w toku (po jej zamknięciu łączone w plik godzinowy).
- `<RYNEK>/<RRRR-MM-DD>/profile.json.gz` — profil zamkniętej doby (spis: `days`): na każdej cenie agresywne kupno
  i sprzedaż oraz zmiana OI minut przypisana cenom w proporcji do wolumenu, w czterech częściach (OI rośnie albo spada
  przy przewadze kupna albo sprzedaży w minucie), wolumen taśmy w każdej minucie; format: src/utils/dayProfile.ts.
- `liq/<RYNEK>/<RRRR-MM-DD>/<GG>.json.gz` — migawki map likwidacji co 5 min (heatmapa likwidacji w czasie): czas, cena
  mark, krok, pokrycie OI, mediana wieku odczytów i kubełki longów i shortów (nominał do 2 cyfr znaczących, bez liczności
  pozycji); `day.json.gz` — wszystkie migawki zamkniętej doby; spis `liq/index.json`; format: src/utils/liqHistory.ts.

Pokrycie (`spans`) to odcinki ciągłego nagrania: luka po zerwaniu połączenia albo restarcie zostaje jawną luką.
Bez adresów portfeli i hashy transakcji. Gałąź zawiera jeden commit z oknem ostatnich dni (starsze dni są usuwane).
Format i odczyt: src/utils/tapeHistory.ts w repo HyperQuant.
