# Cтруктура каталогов
## Структура
* www - Скомпилированные файлы
* node_modules - Установленные зависимости
* src 
  * fonts - Шрифты
  * html - html файлы
    * include - html для подключаемых блоков
      * footer.html
      * head.html
      * header.html
  * img - Общие изображения, для каждой страницы создается своя папка с изображениями
    * <имя страницы> - Изображения для отдельных страниц
  * js - js файлы
    * view - js файлы для отдельных страниц
  * json - json файлы
  * libs - Библиотеки
  * scss - Файлы стилей
    * style.scss - Общий файл стилей, подключается на каждой странице, импортирует файлы из globals
    * globals - Вспомогательные файлы стилей
      * _buttons.scss - Стили для кнопок
      * _fonts.scss - Подключение шрифтов
      * _footer.scss - Стили для футера
      * _form.scss - Стили для формы
      * _header.scss - Стили для шапки
      * _helpers.scss - Разные хэлперы
      * _normalize.scss - Стили для нормализации
      * _theme.scss - Файл для переменных
  * vue - Vue файлы
    * components - Vuejs компоненты

## Описание
      - name-component.vue - отдельные компоненты
      - name-component -    составные компоненты
        - main.vue
        - name-component.vue
        - name-component.vue