# Skill: Nastaveni vzhledu webu podle predlohy

Navod pro AI asistenta (nebo cloveka), jak prenest vzhled z designove
predlohy do webu pres administraci — barvy, pismo, tvary, vlastni CSS/JS
a presety, **bez zasahu do kodu**.

Urceno pro weby postavene na teto platforme (administrace Strapi, sekce
**Web → Vzhled → Design webu**).

## Co je uvnitr

| Soubor | Obsah |
|---|---|
| `SKILL.md` | samotny navod — postup, co umi nastaveni, co uz patri do CSS, kontrolni seznam |
| `CHANGELOG.md` | zmeny navodu podle toho, jak se meni nastaveni vzhledu |

## Instalace

**Claude Code** — zkopiruj slozku do jednoho z techto mist:

```bash
# jen pro jeden projekt
cp -r web-design-from-reference <projekt>/.claude/skills/

# pro vsechny projekty na tomhle pocitaci
cp -r web-design-from-reference ~/.claude/skills/
```

Skill se nacte sam; vyvolas ho popisem ukolu ("nastav vzhled podle teto
predlohy") nebo primo jmenem `web-design-from-reference`.

**Jiny AI asistent** — vloz obsah `SKILL.md` do systemovych instrukci,
projektovych pravidel nebo jako prvni zpravu konverzace. Navod je zamerne
psany bez zavislosti na konkretnim nastroji: nepredpoklada pristup
k repozitari, terminalu ani konkretni sadu nastroju prohlizece.

**Clovek** — precti `SKILL.md` jako pracovni postup. Sekce 8 (automatizovane
ovladani) se te netyka, zbytek ano.

## Kompatibilita

Navod odpovida nastaveni vzhledu ve verzi platformy **1.0.37 a novejsi**
(cast pro sekci kategorii; zbytek plati od 1.0.29).

Rozpoznas to podle toho, ze na strance "Design webu" najdes:

- prepinac **Svetly / tmavy rezim** (v sekci Barvy),
- pole **Pismo pro text** a **Pismo pro nadpisy** (Typografie, vyber z pevneho seznamu — od 2026-10-08, driv pole **Google Font**),
- skupinu **Barvy sekci** (zalozka Sekce webu),
- u presetu tlacitka **Exportovat / Importovat**,
- v zalozce **Pismo** skupinu **Nadpisy a popisky sekci**
  (pribylo 2026-11-10; bez ni plati cast navodu o nadpisech sekci jen pres vlastni CSS),
- ve skupine **Barvy sekci** dvojici **Pozadi pasu s logy** a **Nadpis pasu
  s logy** (pribylo v 1.0.29 spolu se sekci "Logo carousel"),
- v "Rozlozeni casti webu" u pole **Kategorie na hlavni strance** osm
  moznosti vcetne *Motion carousel* a *Coverflow*, a na strance "Hlavni stranka →
  Kategorie na hlavni strance" skupiny **Zobrazeni a rozlozeni**, **Nadpis
  sekce** a **Pohyb a ovladani** (pribylo v 1.0.37),
- ve skupine **Animace** pole pro zpozdeni, prubeh a rozestup a u bloku stranky
  pole **Animace** (pribylo po 1.1.10; bez nich neplati cast navodu o casovani
  a `data-anim`).

V aktualnim formulari jsou polozky v zalozce **Obsah a zverejneni**, text
nadpisu v **Nadpis sekce** a volby pohybu se ukazuji podle rozlozeni.
Skryte volby nejsou odebrane z nastaveni; pri zmene varianty se vrati.

Kdyz neco z toho chybi, mas starsi verzi — cast navodu nepujde pouzit.

## Aktualizace

Navod se udrzuje spolu s nastavenim vzhledu. Kdyz na platforme pribude,
zmizi nebo se prejmenuje pole v "Design webu", meni se i `SKILL.md`
a zapise se radek do `CHANGELOG.md`.

Publikovanou verzi proto obcas stahni znovu — nebo si zkontroluj, jestli
tvoje administrace nenabizi neco, co navod jeste nezna.

Nové varianty poznáte podle voleb **3D otočení karet** a **Kruhový 3D carousel** a ukázky pohybu přímo v administraci.


Volitelný postranní HTML blok poznáte podle záložky **HTML vedle kategorií** (2026-09-09); starší verze ji nemají.
