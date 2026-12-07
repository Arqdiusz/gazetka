# Gazetka – czytnik online

Czytnik gazetki z realistycznym kartkowaniem 3D (biblioteka [StPageFlip](https://github.com/Nodlik/StPageFlip), MIT, ładowana z CDN jsDelivr) i płynnym zoomem.

## Funkcje
- kartkowanie 3D z zaginaniem rogu – stronę można złapać za róg i przeciągnąć (komputer: rozkładówka, telefon: 1 strona)
- strzałki, klawiatura (← →, Home, End), przesunięcie palcem, gest na touchpadzie
- płynny zoom: kółko myszy (w miejscu kursora), podwójne kliknięcie/stuknięcie, szczypanie na telefonie, przyciski +/–; powiększoną stronę przesuwa się myszą/palcem (z bezwładnością) lub strzałkami
- miniatury wszystkich stron, pełny ekran
- link do konkretnej strony: `.../#5` otwiera stronę 5

## Publikacja na GitHub Pages
1. Utwórz repozytorium, np. `gazetka`, i wrzuć do niego `index.html` oraz folder `pages/`.
2. W repozytorium: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
3. Po ~1 minucie gazetka działa pod adresem: `https://arqdiusz.github.io/gazetka/`

## Osadzenie na stronie WWW
```html
<div style="position:relative;width:100%;height:85vh;min-height:520px">
  <iframe src="https://arqdiusz.github.io/gazetka/"
          style="position:absolute;inset:0;width:100%;height:100%;border:0"
          allow="fullscreen" allowfullscreen loading="lazy"
          title="Gazetka świąteczna"></iframe>
</div>
```

## Nowa gazetka
1. Podmień pliki JPG w folderze `pages/`.
2. W `index.html` (na górze skryptu, sekcja `CONFIG`) zmień `title`, `subtitle` i listę `pages`.
Liczba stron może być dowolna.
