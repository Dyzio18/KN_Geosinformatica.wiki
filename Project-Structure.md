# Struktura projektu

## Tree
```
.
├── css
│   ├── bootstrap.min.css
│   ├── font-awesome.min.css
│   └── style.css
|
├── fonts
│   ├── FontAwesome.xxx
│   └── lg.xxx
├── img
│   ├── icons
│   ├── project
│   │   ├── karetki
│   │   └── nord
├── index.html
├── js
│   ├── bootstrap.min.js
│   ├── jquery-3.2.1.min.js
│   ├── light-gallery.min.js
│   ├── popper.min.js
│   ├── script.js
│   └── scroll-entrance.js
├── members.html
├── project-karetki.html
├── project-nord.html
├── README.md
├── sass
│   ├── base
│   │   ├── common.scss
│   │   ├── flex.scss
│   │   ├── helpers.scss
│   │   └── typography.scss
│   ├── components
│   │   ├── button.scss
│   │   └── projects.scss
│   ├── layout
│   │   ├── footer.scss
│   │   ├── header.scss
│   │   └── navbar.scss
│   ├── style.scss
│   └── vendor
│       └── lightgallery.scss
└── todo.txt

```

## Opis
Jest to prosta strona dlatego struktura nie jest b. skomplikowana, jednakże dla łatwiejszego odnalezienia sie napisałem wiki

### SASS
Tutaj piszemy style które zostaną przekompilowane do jednego pliku `css/style.css`

`base` - główne/bazowe elementy strony takie jak typografia, funkcje pomocnicze, 

`vendor` - pliki zewnętrzne np. gdy sciągniesz slider, modal z jakiegos frameworka to dodaj go tutaj

`components` - Wszystke elementy strony które można wyodrębnić, np. buttons, article, cards...

`layout` - Podobnie jak components jedna z tą roznicą że elementy te są głóœną czescią składową dla wielu podstron np, footer, header, navbar...

### Obrazy
Powinny być dobrze skategoryzowane, dlatego najlepiej umieszczac je w osobnych katalogach nadając im nazwe która jest latwa w kategoryzacji np.  zdjecie (mapa rozkładu) do galerii karetki umiescimy w `./img/project/karetki/karetki-mapa-1.jpg`






