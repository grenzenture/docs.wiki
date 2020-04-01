
## CSS переменные
1. Во всех проектах нужно использовать переменные для цветов и шрифтов
1. Переменные храняться в файле  _theme.scss. Путь к файлу в проекте: `src/scss/globals/_theme.scss`
1. Все переменные в UPPERCASE
1. Переменные для цветов нужно начинать с $CLR
1. Переменные для шрифтов нужно начинать с $FONT

Пример: 

```
// Internal variables
$CLR_DARK: #000;
$CLR_LIGHT: #FFFFFF;
$CLR_LIGHT_DARK: #1E1E1E;

// Global variables
$CLR_PRIMARY: #FFD03E;
$CLR_SECONDARY: #FFE593;
$CLR_BACKGROUND: $CLR_LIGHT_GRAY;
$CLR_SHADOW: rgba(61, 141, 48, 0.25);
$CLR_ERROR: #cf4747;
$CLR_BUTTON_HOVER: #F9C62A;
$CLR_BUTTON_ACTIVE: rgb(255, 211, 80);
$CLR_BUTTON_SHADOW: 0px 5px 15px rgba(0, 0, 0, 0.15);
$CLR_TXT_PRIMARY: $CLR_DARK;
$CLR_TXT_SECONDARY: $CLR_GRAY;

// Fonts
$FONT_TXT_PRIMARY: "ProbaPro";
$FONT_TXT_SECONDARY: "ProbaPro";
$FONT_TXT_BUTTONS: "ProbaPro";
$FONT_TXT_CURSIVE: "AmaticSC";
```

## Шрифты
### Подключение шрифтов
1. Шрифты подключаются в файле fonts.scss. Путь к файлу в проекте: `src/scss/globals/fonts.scss`
1. В правиле @font-face нужно указывать локальный шрифт local()
1. Добавлять шрифты в нескольких форматах, чтобы обеспечить поддержку шрифтов браузерами
1. Использовать форматы woff и woff2

Пример:
```
@font-face {
  font-family: 'Source Code Pro';
  src: local('Source Code Pro Medium'),
       local('Source-Code-Pro-Medium'),
       url('SourceCodePro-Medium.woff2') format('woff2'),
       url('SourceCodePro-Medium.woff') format('woff'),
       url('SourceCodePro-Medium.ttf') format('truetype');
   font-weight: 500;
   font-style: normal;
}
```
### Шрифт рубля
Для значка рубля используется специальный шрифт rouble, чтобы его использовать нужно:
1. Подключить шрифт rouble (есть во всех проектах)
2. Добавить класс:
```
.rouble {
  font-family:'rouble';
}
```
3. Выбрать начертание рубля:
* a — Arial Regular
* b — Arial Italic
* c — Arial Bold
* d — Arial Bold Italic
* e — Georgia Regular
* f — Georgia Italic
* g — Georgia Bold
* h — Georgia Bold Italic
* i — Tahoma Regular
* j — Tahoma Bold
* k — Times Regular
* l — Times Italic
* m — Times Bold
* n — Times BoldItalic
* o — Lucida Sans
* p — Lucida Sans Bold
* q — Verdana Regular
* r — Verdana Italic
* s — Verdana Bold
* t — Verdana Bold Italic
* u — Futura
* v — Trump Mediaeval
* w — ITC Studio Script 
3. Применить класс `.rouble` к элементу `span` и подставить букву в зависимости от выбранного начертания:
```
<p>Цена — 150 <span class="rouble">e</span></p>
```
## Разрешения для медиазапросов

```
// Medium screens
@media only screen and (min-width: 641px) {}

// Large screens
@media only screen and (min-width: 1024px) {}
@media only screen and (min-width: 1240px) {}

// XLarge screens
@media only screen and (min-width: 1441px) {}
```