# DESIGN.md – Insta Salon (koncept webu)

Zdroj: Instagram @instasalon.cz (logo, příběhy CENÍK, ADRESA, příspěvky), rezervace Altegio, fotky z jejich příspěvků.
Směr (Taste `style.mjs`, typ *place*, výběr *showcase*): jedna práce (vlasy) v obdélníkovém okně vyříznutém do plné barvy – růžové zdi salonu. Název vlevo, akce vpravo, menu nahoře.

## Barvy (role)
| Token | Hex | Role | Odkud |
|---|---|---|---|
| --zed | #EBA9D6 | plocha úvodu a zvýrazněných pásů | růžové stěny salonu |
| --pudr | #F7F1EF | hlavní pozadí stránky | podklad jejich grafiky „PRICE LIST“ |
| --bila | #FFFFFF | karta ceníku, rám fotky | bílý nábytek |
| --inkoust | #2E1F2A | text, tlačítka, tmavá sekce | – |
| --vino | #8E2F74 | akcentní text, vybraná délka | tmavší odstín jejich růžové |
| --linka | #E07FC4 | linky, tečky, okraje (nikdy text) | růžové štítky v ceníku |
| --tlumena | #6A5964 | vedlejší text na pudru a bílé | – |
| --tlumena-zed | #4A3A45 | vedlejší text na --zed | – |

Kontrast (WCAG): inkoust/zeď 8.3, vino/pudr 6.7, tlumena/pudr 5.8, tlumena-zed/zeď 5.6, bílá/inkoust 15.6, F3C9E3/inkoust 10.6.
Zakázáno: bílý text na --linka nebo --zed (2.6:1, nevyhovuje).

## Typografie
- Nadpisy: Tenor Sans 400, letter-spacing -0.02em, řádkování 1.08 (Taste).
- Text a menu: Instrument Sans 400/500/600; menu 470.
- Logo „Insta Salon“: Tenor Sans „Insta“ + Parisienne „Salon“ (jejich psací logo) – jen v logu.
- Škála (rem): 0.8125 popisky · 1 text · 1.25 velké odstavce/ceny malé · 1.75 ceny · 2.5 nadpis sekce (mobil 2) · 4.5 úvodní nadpis (mobil 2.6). Poměr mezi úrovněmi ≥1.25.
- Ceny: tabulkové číslice (font-variant-numeric: tabular-nums).
- Délka řádku textu max 65ch.

## Rozestupy (základ 8 px)
4 · 8 · 16 · 24 · 32 · 48 · 64 · 96 px. Sekce: 96 px nahoře i dole (mobil 64). Nad nadpisem víc místa než pod ním.

## Zaoblení a stíny
- Zaoblení 0 (hranaté jako jejich rámy a police); výjimka tečky na linkách (kruh).
- Jediný stín: fotka v úvodu „vystoupí ze zdi“ – 0 24px 48px rgba(94,35,80,.28). Jinde stíny nejsou.

## Komponenty
- Tlačítko (.ts-button): plné --inkoust, text bílý, 600, výška ≥48 px, :active scale(.97), přechod 160 ms cubic-bezier(.23,1,.32,1) (Emil).
- Odkaz: --vino, podtržení s offsetem 3px.
- Pravítko délky: 5 tlačítek 30–75 cm na linii --linka, vybrané plné --vino s bílým textem, aria-pressed.
- Karta ceníku: bílá, horní okraj 4 px --linka, řádky oddělené 1px #EFDBE8.
- Řádek ceníku: název · tečkovaná linka · cena.
- Před/po: dvě fotky vedle sebe stejné výšky, popisek pod fotkou.
- Otázky: <details>, znaménko +/– v --vino.
- Mobil: spodní lišta „Rezervovat termín“ trvale.
- Fokus: outline 2px --vino, offset 3px. Výběr textu: pozadí --zed.

## Pohyb
Jediný záměrný efekt: při výběru délky se ceny krátce prolnou (opacity 0.4→1, 220 ms ease-out). Bez animace při prefers-reduced-motion. Žádné vynořování sekcí.

## Fakta (neměnit, nevymýšlet)
Ceny přesně z příběhů CENÍK; Boost Up bez ceny („cenu doplníme“). Adresa Dr. Martínka 1590/6, 2. patro, Ostrava-Hrabůvka, zastávka Hrabůvka, poliklinika. Pracují každý den. −10 % první návštěva, rovný střih jako dárek (keratin/botox, rekonstrukce, barvení, odbarvování, prodloužení, peeling), domácí péče na míru zdarma, konzultace zdarma. Master / top-master. Rezervace: https://n1467613.alteg.io (vyberete mastera, službu, datum a čas). Recenze nemají – žádné nepřidávat.
