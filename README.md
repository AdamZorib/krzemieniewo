# Krzemieniewo · Krummensee

Kronika wsi w gminie Czarne, powiat człuchowski. Wydanie z 20 grudnia 2026 r.

## Czytanie

Po rozpakowaniu otwórz `index.html`. Kronika zawiera 81 pozycji bibliograficznych, 43 pozycje w czytelni, dwie mapy z punktami i niemieckie streszczenie. Wybierz przypis, żeby przejść do opisu źródła. Przy powiększaniu skanu można sprawdzić, co znajduje się w sąsiednich wierszach.

Osobną opowieść „Którędy do szkoły?” otwiera plik `opowiesc.html`. Prolog, 28 rozdziałów i epilog liczą łącznie 6026 słów. Przy tempie 180–200 słów na minutę lektura zajmuje 30–34 minuty. To wydanie tekstowe bez nagrania audio.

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
