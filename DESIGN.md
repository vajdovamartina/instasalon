# DESIGN.md · Insta Salon (koncept webu)

Systém je odvozený z podkladů salonu: ceník na Instagramu (Montserrat, pudrové pozadí, růžové akcenty), logo „Insta Salon“ s psaným „Salon“ a fotky jejich práce. Web staví jen z hodnot níže.

## Barvy

| Token | Hodnota | Role |
|---|---|---|
| `--noc` | #24161F | tmavé plochy (úvod, kontakt, patička), text na růžové |
| `--noc2` | #33212D | karty na tmavém podkladu |
| `--ruz` | #F3C9E3 | hlavní akcent: tlačítka, logo, odkazy na tmavé |
| `--ruz2` | #EBA9D6 | hover tlačítek |
| `--linka` | #E07FC4 | fokus a aktivní stav (posuvník před/po) |
| `--vino` | #8E2F74 | akcentní text na světlém podkladu |
| `--pudr` | #F7F1EF | světlé pozadí stránky (z ceníku salonu) |
| `--ink` | #2E1F2A | hlavní text na světlém |
| `--tlum` | #6A5964 | vedlejší text na světlém |
| `--tlum-noc` | #D9C3D1 | vedlejší text na tmavém |
| `--oddel` | #EFDBE8 | oddělovače a rámečky na světlém |

Kontrast (měřeno skriptem): všechny páry textu a pozadí 5.6:1 až 21:1. Text přes fotku v úvodu je aspoň 4.5:1 díky tmavému přechodu (vlevo na počítači, nahoře a dole na mobilu, pruh za menu).

## Písmo

- **Montserrat** (variabilní, vlastní hosting, latin + latin-ext): veškerý text.
- **Parisienne**: jen slovo „Salon“ v logu.

Škála: H1 úvodu `min(7.4vw, 3.6rem)` / 800 / řádkování 1.04; H2 sekcí kolem 2–2.5rem / 800; perex 1.125rem / 500; text 1rem / 1.55; drobný text .8125–.9375rem / 600. Ceny mají `tabular-nums`.

## Rozestupy a tvary

- Základ 8 px; sekce 96 px na počítači, 56–64 px na mobilu; obsah max. 1200 px.
- Zaoblení `--r: 20px` u karet a fotek, tlačítka a přepínače délek jako pilulka (jako na Instagramu salonu).
- Stíny jen neutrální tmavé, žádná barevná záře.

## Komponenty

1. Proužek „Koncept webu · neoficiální návrh“.
2. Úvod: fotka přes celou šířku (`.uvod-foto`), tmavý přechod, H1 „Keratin, který vydrží až 6–8 měsíců“, sleva na první návštěvu, tlačítko do rezervačního systému Altegio a odkaz na ceník.
3. Před a po: posuvník s rukojetí (range input, ovládání i klávesnicí).
4. Ceník: přepínač délky vlasů (30–75 cm), karty služeb s cenami master / top master, příplatky.
5. „Mýtus vs. pravda“: karty k posouvání do strany.
6. Další služby (odbarvování, prodloužení, péče o pokožku hlavy) v rámečcích.
7. Výhody jako štítky.
8. Kontakt: adresa s odkazem do map, telefon, WhatsApp, Instagram, otevírací doba.
9. Patička s místem pro provozovatele a IČO.
10. Mobil: spodní lišta „Rezervovat termín“, skrytá, dokud je vidět úvod.

## Pohyb (podle Emila Kowalského)

- Křivky: `--ease-out` cubic-bezier(.23,1,.32,1), `--ease-io` cubic-bezier(.77,0,.175,1).
- Úvod: fotka se jemně přiblíží (1.4 s, jen při načtení), texty vyjedou o 20 px za 700 ms postupně.
- Odhalení při scrollu: 16 px / 500 ms (mobil 12 px / 450 ms), jen jednou.
- Paralaxa fotky v úvodu jen na počítači s myší, `transform` přímo na prvku.
- Ukázka posuvníku před/po: `transform` + `clip-path`, 700 ms.
- Stisk tlačítka: scale .97, 160 ms.
- Vše se vypne při `prefers-reduced-motion`.

## Přístupnost

- Viditelný fokus u všech 23 ovládacích prvků (počítač) / 21 (mobil), logické pořadí tabulátoru.
- Celý obsah včetně kontaktu je v `<main>`.
- Dotykové cíle aspoň 44 px.
