# Krzemieniewo · Krummensee

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 21 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Liczba pozycji bibliograficznych wynosi 274. Kronika zawiera reprodukcje w czytelni (69), dwie mapy z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Którędy do szkoły?” otwiera plik `opowiesc.html`. Prolog, 38 rozdziałów i epilog liczą łącznie około 5400 słów tekstu głównego. Przy tempie 200 słów na minutę lektura zajmuje około 27 min. To wydanie tekstowe bez nagrania audio.

Opowieść można też odsłuchać na stronie. Nagrania z katalogu `audio` czyta głos syntetyczny Google Chirp 3 HD (Algieba).

Obie strony, ilustracje i kroje pisma działają lokalnie. Odsyłacze do bibliotek, archiwów i sąsiednich kronik wymagają internetu.

## Publikacja na GitHub Pages

Rozpakuj ZIP. Do głównego katalogu repozytorium `krzemieniewo` skopiuj **zawartość** katalogu wydania, łącznie z ukrytym plikiem `.nojekyll`. Plik `index.html` ma leżeć bezpośrednio w katalogu publikacji. Strona działa bez kompilacji. Po włączeniu Pages dla głównego katalogu gałęzi publikacyjnej sprawdź stronę główną, powiększanie mapy i przypis w opowieści.

### Polecenie dla Claude Code

> Przygotuj publikację tej kroniki w repozytorium adamzorib/krzemieniewo. Sprawdź bieżący katalog, zdalny adres i lokalne zmiany. Zachowaj pliki niezwiązane z kroniką. Przenieś zawartość rozpakowanego folderu wydania do katalogu głównego repozytorium, zachowując ścieżki względne, podkatalogi i .nojekyll. Uruchom python3 narzedzia/sprawdz.py. Po udanym teście sprawdź różnice, wykonaj commit i wypchnij zmiany. Sprawdź konfigurację Pages oraz działanie obu stron po wdrożeniu.

## Późniejsze poprawki

Edytuj teksty w `index.html` i `opowiesc.html`. Po zmianie faktów sprawdź oba teksty. Kopie redakcyjne `Kronika.md` oraz `Zrodla.csv` powstają z głównej kroniki. Eksport zastępuje te dwie kopie. W katalogu głównym uruchom kolejno

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
```

Skrypty korzystają ze standardowej biblioteki Pythona 3. Kontrola sprawdza m.in. pliki lokalne, wewnętrzne odsyłacze, spis rozdziałów, ilustracje oraz spójność kopii. Dostępność serwisów zewnętrznych może się zmieniać.

## Źródła i ilustracje

- Zdjęcia kościoła © MOs810, 8 marca 2016, Wikimedia Commons, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Zmniejszono rozdzielczość i zmieniono format na WebP. Oryginały są też w bibliografii pod numerami 30–33.
  - [foto7.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Krzemieniewo,_gm._Czarne)_(Christ_the_King_church_in_Krzemieniewo)_(7).JPG>)
  - [foto3.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Krzemieniewo,_gm._Czarne)_(Christ_the_King_church_in_Krzemieniewo)_(3).JPG>)
  - [foto6.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Krzemieniewo,_gm._Czarne)_(Christ_the_King_church_in_Krzemieniewo)_(6).JPG>)
  - [foto8.webp](<https://commons.wikimedia.org/wiki/File:MOs810,_WG_2015_54_Okonecczyzna_(Krzemieniewo,_gm._Czarne)_(Christ_the_King_church_in_Krzemieniewo).JPG>)

- Okładka w pliku `assets/krajobraz.webp` jest współczesną ilustracją stworzoną z pomocą AI na podstawie zdjęcia nr 7 autorstwa MOs810. Zmieniono styl, perspektywę i otoczenie, dodano postacie. Ilustracja na tej samej licencji [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Nie jest dokumentem archiwalnym.
- Dwie mapy wykorzystują wycinki arkusza Ruthenberg 2368 (976), Meßtischblatt, 1∶25 000, wydanie z 1934 roku z uzupełnieniami z 1935 roku. Zbiory IfL w Lipsku, skan z Archiwum Map WIG. Punkty służą orientacji na dawnej mapie.
- Skany nadań z 1354 i 1378 roku pochodzą z edycji Paula Panskego z 1921 roku. Bibliografia rozróżnia odczyty dokumentów, późniejsze opracowania, wspomnienia i opisy katalogowe. Poszczególne pliki alfabetyczne katastru Drefsa są osobnymi pozycjami. Zbieżność serii Crummensee i Brunmunsie to hipoteza do zbadania w materiałach źródłowych.
- Zostaw przy obrazach podpisy, odnośniki i atrybucję autorów. Licencje krojów pisma znajdują się w katalogu `assets`. Zdjęcia z Commons, opracowania i reprodukcje pochodzą z różnych zbiorów i nie mają jednej wspólnej licencji.

## Uzupełnienia z 21 grudnia 2026 r.

Nowe reprodukcje są fragmentami druków. Przypis pod każdą reprodukcją prowadzi do całego dokumentu. Przy relacjach osobistych podano autora i okoliczności powstania. Tropy archiwalne opisane w inwentarzach wymagają sprawdzenia w samych aktach.

- [Gmina wiejska Cierznie, 27/800/0](https://www.szukajwarchiwach.gov.pl/zespol/-/zespol/76966)
- [Dz.U. z 1953 r. nr 41, poz. 194](https://dziennikustaw.gov.pl/D1953041019401.pdf#page=2)
- [„Głos Pomorza”, przygotowania do roku szkolnego 1986/87](https://bibliotekacyfrowa.eu/Content/6063/Image001.pdf#page=8)
- [Wykaz dróg, Dz. Urz. Woj. Słupskiego, 11 VII 1988 r.](https://bibliotekacyfrowa.eu/Content/434/465.pdf#page=11)
- [„Głos Czarnego”, 13 IX 1995 r., s. 6](https://bibliotekacyfrowa.eu/Content/29536/29711-0001.pdf#page=6)
- [„Głos Pomorza”, wydanie z 21–22 X 1989 r.](https://bibliotekacyfrowa.eu/Content/4403/Image0001.pdf#page=11)
- [„Głos Czarnego”, Pomagają szkole](https://bibliotekacyfrowa.eu/Content/26337/28063-0001.pdf#page=6)
- [„Głos Czarnego”, 24 I 1994 r.](https://bibliotekacyfrowa.eu/Content/51587/29066.pdf#page=6)
- [Zarząd Gminy Czarne, ogłoszenie o renowacji zbiornika](https://bibliotekacyfrowa.eu/Content/27227/29238-0001.pdf#page=6)
- [„Dziennik Człuchowski”, 7 I 2000 r.](https://bibliotekacyfrowa.eu/Content/59837/66346.pdf#page=3)
- [Nowa budowa, „Głos Pomorza”, 5 IV 2001 r.](https://bibliotekacyfrowa.eu/Content/15309/PDF/9324-0001.pdf#page=14)
- [Sala z poślizgiem, „Dziennik Człuchowski”, 14 IX 2001 r.](https://bibliotekacyfrowa.eu/Content/67609/74219.pdf#page=3)
- [Kolejne koło, „Dziennik Człuchowski”, nr 9 (174), 1 III 2002 r.](https://bibliotekacyfrowa.eu/Content/67392/PDF/74117.pdf#page=6)
- [Uchwała Rady Miejskiej w Czarnem nr XII/79/07 z 21 XI 2007 r.](https://www.uw.gda.pl/du/2008/Nr_34_08.pdf#page=44)
- [Strategia Rozwiązywania Problemów Społecznych Gminy Czarne na lata 2026–2032](https://rada.czarne.pl/pliki/czarne/zalaczniki/514/0007-2-2026.pdf#page=14)
