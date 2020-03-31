1. Во всех проектах нужно использовать переменные для цветов и шрифтов.
1. Все переменные в UPPERCASE
1. Переменные для цвета нужно начинать с $CLR, для шрифта с $FONT

Пример: 

```
$CLR_PRIMARY: #1F64EB;
$CLR_SECONDARY: #0A3A99;
$CLR_GRAY: #909090;

$FONT_BUTTONS: "Montserrat Alternates";
```

Разрешения для медиазапросов:

```
// Medium screens
@media only screen and (min-width: 641px) {}

// Large screens
@media only screen and (min-width: 1024px) {}
@media only screen and (min-width: 1240px) {}

// XLarge screens
@media only screen and (min-width: 1441px) {}
```