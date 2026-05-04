# Поле «Any other notes»

Скопировать в форму `claude.ai/design`. Это самое важное поле — оно задаёт правила, по которым Claude будет генерить артефакты.

---

```
=== PALETTE ===
Primary background:   #F4EFE6  (cream)
Warm accent bg:       #EDE5D4  (warmer cream)
Dark surface:         #1B1813  (dark chocolate ink) — used on covers, KP-sheets, business cards
Card / pure white:    #FFFFFF
Body text on cream:   #1B1813
Secondary text:       #3B3530
Muted text:           #7A7066
Light muted:          #B0A698
Gold (foil):          #B8985E  — primary accent, kickers, dividers, prices
Gold soft (highlight):#D8C9A4  — italic accents, used for "II" Roman numerals
Gold deep (shadow):   #8B7340  — for foil gradient depth, never solid
Hairline rule:        #D8CFBE
Soft hairline:        #E8E1D2

Use gold sparingly. It only ever marks: kickers (caps tracked text), Roman numerals, prices, hairline rules, the dot-separator in the lockup, the monogram stamp. Never on body copy, never as a button fill, never as background blocks.

=== TYPOGRAPHY ===
- Headlines + italic accents:  "Lora", Georgia, serif  (weights 400/500, italic 400)
- Body, UI, kickers, captions: "Manrope", system-ui, sans-serif  (weights 300–700)
- Numbers, doc-IDs, tabular:    "JetBrains Mono", ui-monospace  (weight 400)
Load via Google Fonts: family=Lora:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Manrope:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400

Headline scale (web): h1 88px / h2 44px / h3 28px / h4 18px. Letter-spacing slightly tightened on h1/h2 (-0.02em / -0.015em).
Print scale: h1 38pt / h2 22pt / h3 14pt / h4 11pt — same proportions.
Body line-height 1.6 (web) / 1.55 (print). Generous.

The "kicker" pattern is mandatory for section labels: 11px Manrope 600, uppercase, letter-spacing 0.22em, color gold. Always.

=== LOCKUP / LOGO ===
Canonical lockup is text-set, not a graphic:
  Кожа<span class="div">·</span>Мебель
- Lora 500, uppercase, letter-spacing 0.14em
- The middle dot is gold (#B8985E)
- On dark surfaces lockup uses gold-soft (#D8C9A4) and the dot is brighter gold

Monogram: a single capital "К" on dark, used as a foil-stamp in the upper-right corner of A4 sheets. SVG provided.

DO NOT generate alternative wordmark logos, illustrations, mascots, or symbol-marks. The brand has no symbol — it has a typeset wordmark and a monogram. Claude should treat the lockup as a fixed string, not a thing to redraw.

=== SURFACES (composition rules) ===
Two surface modes:
1) "Cream sheet" — bg #F4EFE6, dark text. Used for landing pages, light-mode KP, web reading material.
2) "Ink sheet" — bg #1B1813 (or matte #0F0D0A for print KP), text #FFF8EC / #E9DCB8, gold #B8985E for accents. Used for covers, A4 commercial proposals, business cards.

Never mix on the same screen — always one mode per section. Transitions between sections are by full-bleed background color change, not patterns.

=== DECORATION ===
- Hairline gold rules (1px / 0.5pt) at 0.18–0.30 opacity to separate sections.
- Italic Roman numerals (I, II, III, IV) in Lora italic gold-soft for tier markers.
- Foil utility: linear-gradient(135deg, #D8C9A4 0%, #B8985E 45%, #8B7340 100%) clipped to text. ON SCREEN ONLY. In print fallback to flat #B8985E.
- "Kicker": tiny tracked-out caps in gold above titles (`КОММЕРЧЕСКОЕ ПРЕДЛОЖЕНИЕ`, `ФАСАДЫ`, `ОСНАЩЕНИЕ`).
- A drop-cap on opening letters of long-form copy — Lora serif, gold, ~5x line height.
- Numerals are tabular (`font-feature-settings: "tnum"`) wherever they line up vertically — prices, dates, doc numbers.

NO icons (except minimal line icons on business cards: pin, phone, mail, globe — 1.4 stroke gold).
NO drop shadows, NO rounded buttons, NO gradients other than the foil text effect.
NO decorative dividers, ornamental borders, flourishes. Hairline rules only.

=== TONE OF VOICE (RU) ===
Always Russian, formal "вы", first-person plural ("мы") or impersonal. Never "я". Warm but reserved.

DO write:
- "Сказали — сделали"
- "Делаем кухни. Уверены в результате — вы останетесь довольны"
- "Цены указаны под ключ"

DO NOT write:
- "Лучшие в Крыму", "премиум", "от 1 миллиона рублей"
- "Эксклюзивно", "только у нас", "гарантируем 100%"
- "Осуществляем производство", "в кратчайшие сроки", "индивидуальный подход", "широкий ассортимент"
- Exclamation marks. Slogans with timers. Discounts and promos.

=== LAYOUT GRAMMAR ===
- Web container: max-width 1180px, padding 0 40px. Narrow content max-width 820px.
- Print sheet: A4 portrait, padding 14mm 16mm, fixed 297mm height.
- Big sections breathe: 100–140px vertical padding on web, generous mm on print.
- Left-align text, never center long copy. Centered set is reserved for business-card front and cover headlines.
- Section heads use a 2-column layout: tiny italic gold number on the left, h2 on the right, separated by hairline rule below.

=== WHEN GENERATING NEW ARTIFACTS ===
- Always pull tokens from tokens.css. Don't invent new colors.
- Mirror the structure of examples/kp-landing.html for any web-page artifact, examples/kp-print.html for any A4 print artifact.
- For new sheet types (calendar, certificate, etc.) start from _brand.css and only add what's missing.
- If a new color is truly needed (e.g. one accent for charts), pick from the existing palette first; if impossible, propose ONE addition and explain why.
```

---

## Что НЕ писать в это поле

- Бизнес-метрики, цены, KPI — это шум, дизайн-системе они не нужны.
- Истории клиентов, отзывы — отдельный контентный слой, к визуалу не относится.
- Названия конкретных проектов («КП Заваденко») — это примеры, а не правила.
