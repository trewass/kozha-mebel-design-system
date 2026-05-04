# Шрифты

В системе используются три семейства, все Google Fonts (OFL). Файлы лежат рядом — в `assets/fonts/` — это variable fonts (по 1–2 файла на семейство, все веса внутри).

---

## Файлы

| Файл | Что внутри |
|---|---|
| `assets/fonts/Lora-VariableFont_wght.ttf` | Lora, веса 400–700, прямое начертание |
| `assets/fonts/Lora-Italic-VariableFont_wght.ttf` | Lora, веса 400–700, италик |
| `assets/fonts/Manrope-VariableFont_wght.ttf` | Manrope, веса 200–800, прямое |
| `assets/fonts/JetBrainsMono-VariableFont_wght.ttf` | JetBrains Mono, веса 100–800, прямое |

Источник — официальный репо Google Fonts (`github.com/google/fonts/tree/main/ofl`).

---

## Зачем файлы (если есть Google Fonts CDN)

Claude Design рендерит превью в песочнице и не достаёт `@import url(fonts.googleapis.com/...)`. Поэтому файлы лежат прямо в репо — Claude их подхватывает, типографика не съезжает на substitute web fonts.

В реальном продакшене (сайт, KP-лендинги, печать) шрифты по-прежнему грузятся с Google Fonts CDN — это быстро и кэшируется.

---

## Подключение (для рабочего кода — без изменений)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Manrope:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400&display=swap" rel="stylesheet">
```

Или через CSS `@import` (как сделано в `tokens.css`).

---

## Веса, которые реально используем

| Семейство | Веса | Где |
|---|---|---|
| Lora | 400, 500 | Заголовки h1–h3, lockup |
| Lora italic | 400 | Подзаголовки, римские цифры, drop-cap |
| Manrope | 400 | Основной текст |
| Manrope | 500 | h4, имена, акценты |
| Manrope | 600 | Кикеры, заголовки секций KP |
| JetBrains Mono | 400 | doc-ID, числа в таблицах, телефоны |

---

## Резервные стеки

```css
font-family: 'Lora', Georgia, serif;
font-family: 'Manrope', system-ui, -apple-system, sans-serif;
font-family: 'JetBrains Mono', ui-monospace, monospace;
```

---

## Лицензия

Все три — **SIL Open Font License (OFL)**. Можно встраивать на сайтах, в КП, в печатных макетах, передавать клиентам и подрядчикам — без ограничений и оплаты.
