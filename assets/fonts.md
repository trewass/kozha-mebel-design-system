# Шрифты

Грузим только через Google Fonts. Локальных `.woff2` файлов не держим — это упрощает дистрибуцию.

---

## Один URL для всех трёх семейств

```
https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Manrope:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400&display=swap
```

Подключение в HTML:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="<URL выше>" rel="stylesheet">
```

Подключение в CSS (так сделано в `tokens.css`):

```css
@import url('<URL выше>');
```

---

## Веса, которые реально используем

| Семейство | Веса | Где |
|---|---|---|
| Lora 400 | заголовки h1–h3, lockup | |
| Lora 500 | lockup на тёмном | |
| Lora 600 | (резерв) | |
| Lora italic 400 | подзаголовки, римские цифры, цитаты, drop-cap | |
| Lora italic 500 | (резерв) | |
| Manrope 300 | (резерв) | |
| Manrope 400 | основной текст | |
| Manrope 500 | h4, имена, акценты в body | |
| Manrope 600 | кикеры, заголовки секций в KP | |
| Manrope 700 | (резерв, лучше не использовать) | |
| JetBrains Mono 400 | doc-ID, числа в таблицах, телефоны | |

---

## Резервные стеки

```css
font-family: 'Lora', Georgia, serif;
font-family: 'Manrope', system-ui, -apple-system, sans-serif;
font-family: 'JetBrains Mono', ui-monospace, monospace;
```

---

## Лицензии

Все три — Google Fonts, **Open Font License (OFL)**. Можно встраивать на сайтах, в КП, в печатных макетах, передавать клиентам — без ограничений.
