# Changelog

Zmeny navodu. Radek pribyva pokazde, kdyz se zmeni nastaveni vzhledu
v administraci — viz `.claude/rules/design-settings.md` v repozitari
platformy.

Format radku: `datum — verze platformy — co se zmenilo v nastaveni — co se
zmenilo v navodu`.

## 2026-12-05 — 1.1.10+ — Preset muze nest stavbu uvodni stranky

- Pri ulozeni presetu lze prilozit stavbu uvodni stranky (jen typy a rozlozeni bloku, bez obsahu) a po pouziti z ni zalozit stranku. Navod popisuje postup v casti 7 a novou tridu `.block-image-placeholder` (ramecek misto chybejiciho obrazku, jen v nahledu).
- 2026-12-06: karta presetu, detail presetu a okno importu ukazuji rozbalovaci seznam bloku, ktere preset nese. Navod to zminuje v casti 7.
- 2026-12-06: stavba nese i sekce hlavni stranky (slidery, kategorie, aktualni clanky, loga) a po pouziti presetu je nastavi tlacitko "Nastavit sekce uvodu podle presetu". Navod to popisuje v casti 7; ramecek `.block-image-placeholder` je v nahledu nove i u slidu, kategorie a loga bez obrazku.

## 2026-12-05 — 1.1.10+ — Animace pri scrollovani: casovani a volba u bloku a sekci

- Design → Animace ma nove zpozdeni, prubeh a rozestup; u kazdeho bloku stranky a sekce hlavni stranky se voli druh animace (mimo Design webu, preset ho nenese). V navodu pribyly promenne `--reveal-delay`, `--reveal-easing`, `--reveal-stagger` a atribut `data-anim`.

## 2026-12-04 — 1.1.9+ — Menu: polozka jen jako tlacitko, upresneni trid

- Volba „Položka s podpoložkami je jen tlačítko“ vykresli polozku jako `<button class="menu-item">`; vlastni CSS ma cilit `.main-menu .menu-item`, ne `.main-menu a`. V navodu doplneny tridy `menu--mega`, `menu--animated` a promenna `--submenu-inset`; `.submenu-card` nese i seznam na telefonu.

## 2026-12-04 — 1.1.9+ — Menu: siroka karta s podpolozkami a animace

- Web → Vzhled → Menu → Zobrazeni na webu ma nove nastaveni karty s podpolozkami (mala / na sirku obsahu / pres celou stranku), animaci, rychlost, prubeh, postupne najizdeni polozek a ztmaveni stranky. Podpolozky siroke karty nesou nadpis sloupce, sdeleni, obrazek a zvyraznenou kartu. Design webu se nemeni; v navodu pribyly tridy `.submenu-*`, tridy `menu--*` na `.main-menu` a promenne `--submenu-duration`, `--submenu-easing`, `--submenu-max-width`.

## 2026-12-03 — 1.1.9+ — Design webu: odkaz na obsah sekce

- Po kliknuti na sekci hlavni stranky v nahledu je nad nastavenim casti i tlacitko "Upravit obsah sekce" (otevre editor slideru, kategorii, clanku, log, obchodu nebo stranky). Prehled Webu ukazuje skutecnou hlavni stranku misto mapy. Nastaveni vzhledu se nemeni; v navodu doplnena veta u vyberu casti.

## 2026-12-03 — 1.1.8+ — Design webu: zlom nahledu 1080 px

- Nahled vpravo se meni na tlacitko "Nahled a napoveda" pod 1080 px (driv 1100 px), stejne jako zbytek administrace; "Vybirat casti" je pod touto sirkou ve vychozim stavu vypnute. V navodu opravena sirka v casti o nahledu.

## 2026-12-03 — 1.1.8+ — Design webu: klik na cast webu

- Klik na hlavicku, tlacitko, text, sekci hlavni stranky, paticku nebo pozadi v nahledu otevre v zalozce Doladit jen nastaveni te casti ("Vsechna nastaveni" vrati cely seznam); stejne casti jsou tlacitka "Upravit cast webu" v Zakladu. Prepinac "Vybirat casti" nad nahledem: vypnuty = web se da prochazet. Pole, tokeny ani presety se nezmenily. Navod: doplnen postup hledani nastaveni klikem.

## 2026-12-03 — 1.1.8+ — Design webu: skutecny web v nahledu

- Nahled vpravo na strance Design webu ukazuje skutecny web s navrhem (obnova do vteriny, prepinac Mobil / Tablet / Pocitac, da se proklikat, tlacitko Nacist znovu). Kod z administrace (vlastni JS, mereni, vyskakovaci okna, cookie lista) v nem nebezi. Bez nastavene adresy nahledu zustava zjednodusena ukazka. Pole, tokeny ani presety se nezmenily. Navod: cast o nahledu prepsana.

## 2026-12-03 — 1.1.8+ — Design webu: navrh a Zverejnit

- Zmeny na strance Design webu se ukladaji jako navrh (do vteriny, samy) a na web jdou az tlacitkem Zverejnit. Pribyla tlacitka Zpet / Znovu, Zahodit navrh a po zverejneni Vratit predchozi vzhled. Pole, tokeny ani presety se nezmenily. Navod: kroky "uloz" prepsany na "zverejni", doplnena cast o navrhu.

## 2026-12-03 — 1.1.8+ — Design webu: Sablony / Zaklad / Doladit / Vlastni kod

- Stranka Design webu ma misto sedmi zalozek ctyri: Sablony (presety), Zaklad (12 hlavnich voleb), Doladit (vsechna pole v rozbalovacich skupinach), Vlastni kod. Pole, tokeny ani presety se nezmenily. Zmena barvy v Zakladu prebarvi i pole se stejnou barvou. Navod: prepsana cast "Kde to na strance je" a poradi "nejdriv Zaklad, potom Doladit".

## 2026-12-02 — 1.1.6+ — Google recenze v panelech ze siti

- Panel ze socialni site umi Google recenze (napojeny ucet "Google recenze") a ma treti rozlozeni "Odznak s hodnocenim". Nastaveni vzhledu se nemeni; pribyly tridy pro vlastni CSS: `.social-feed--badge`, `.social-feed__summary`, `.social-feed__score`, `.social-feed__stars`, `.social-feed__count`, `.social-feed__author`, `.social-feed__avatar` (karta recenze ma `data-kind="review"`, panel `data-platform="google"`). Hvezdicky maji barvu textu; jinou jim date pres `.social-feed__stars { color: ... }`. Navod: doplnen seznam trid.

## 2026-11-27 — 1.1.1+ — rozlozeni "minimal" respektuje barvy, tmavy preset

- Hlavicka v rozlozeni "minimal" uz neni pruhledna (pri posunu pod ni prosvital obsah): ma barvu stranky, a kdyz je vyplnena "Barva pozadi hlavicky" nebo jeji prechod, pouzije se ta. Paticka "minimal" kresli spodni pruh pruhledne jen do chvile, nez vyplnite barvu spodniho pruhu nebo jeho textu – pak se pouziji. Preset "Pulnocni medena" nove zapina tmavy rezim a jako hlavni barvu nese svetlou med (tmava mela na tmavem pozadi kontrast 2,8 : 1). Tridy ani promenne se nemeni. Navod: beze zmeny postupu, jen pocitejte s tim, ze barvy hlavicky a spodniho pruhu plati ve vsech rozlozenich.
- "Akcentni barva" (`--tertiary`) se nove na webu opravdu kresli: hvezdicky hodnoceni v bloku Reference, linka u citace v textu (`.text-column blockquote`) a ramecek zvyrazneneho tarifu v Ceniku. Drive ji necetla zadna komponenta. Nese jen grafiku, ne text – u svetlych palet ma proti pozadi kontrast pod 3 : 1, coz u dekorace nevadi, ale text v ni citelny neni. Navod: radek Barvy v tabulce nastaveni.
- Blok Caste otazky ma novy vychozi vzhled: kazda otazka je karta (`.block-faq__item` s podkladem `--color-surface`, rameckem `--border-color` a zaoblenim `--card-radius`), mezi kartami je mezera a vpravo plus/minus misto trojuhelniku (kresli ho `.block-faq__question::after` barvou textu). Tridy se nemeni. Vlastni CSS, ktere pocitalo s linkou pod otazkou (`border-bottom` na `.block-faq__item`), je potreba zkontrolovat. Odpoved se otevira a zavira plynule (0,3 s, vypnuto pri omezenem pohybu); ve starsich prohlizecich se prepne hned.
- Bloky stranky maji jednotny vzhled. Mezi bloky je svisla mezera (drive se dotykaly). Nadpisy bloku Vyzva k akci, Cenik, Odpocet, Tlacitko do funnelu, Pokladna, Vyhody a Reference se ridi nastavenim "Nadpisy a popisky sekci" (maji tridu `section-title`, uvodni text `section-intro`) – drive mely pevnych 24 px. Vyzva k akci je pruh s podkladem, rameckem a tlacitkem (`.btn--primary`), blok Sloupce je opravdu ve sloupcich a popisek obrazku je tlumeny a na stredu. Textovy blok na hlavni strance respektuje "Sirku obsahu". Nove tridy nevznikly. Vlastni CSS, ktere si mezery mezi bloky nebo vzhled vyzvy k akci resilo samo, je potreba zkontrolovat.
- Sekce hlavni stranky: Kategorie v rozlozeni "Karty" znovu ukazuji nazev a popis pod fotkou (byly oriznute), karty Aktualnich clanku se ridi "Zaoblenim karet" a "Stinem" (drive vzdy zaoblene se stinem) a jejich nadpis je vlevo, pole pro e-mail v Odberu novinek ma ramecek viditelny i na tmave palete, v hlavicce "minimal" uz na mobilu nelezi tlacitko menu pres logo. Presety Seversky chladny a Lesni bylinny maji o stupen tmavsi tlumeny text a Lesni svetlejsi odkazy v paticce (kontrast). Tridy ani promenne se nemeni.

## 2026-11-27 — 1.0.99+ — captcha ve formulari

- "Design a pokrocile" se nemeni. Blok Formular ma u formulare s captchou nove verejne tridy `form-block__captcha` (misto pro widget Cloudflare Turnstile, prazdne se skryje), `form-block__captcha-notice` a `form-block__captcha-link` (veta s odkazy na podminky Googlu u reCAPTCHA). Odznak reCAPTCHA (`.grecaptcha-badge`) je schvalne skryty – nezobrazovat ho vlastnim CSS bez te vety. Navod: seznam trid v SKILL.md.

## 2026-11-23 — 1.0.88+ — blok Formular (vlastni formulare)

- "Design a pokrocile" se nemeni. Novy blok stranky „Formular“ (formulare z Marketing → Formulare) s verejnymi tridami `form-block`, `__heading`, `__text`, `__status`, `__success`, `__form`, `__summary`, `__required-hint`, `__field`, `__label`, `__required`, `__input`, `__choices`, `__choices--invalid`, `__choice`, `__consent`, `__link`, `__help`, `__error`, `__button`. Zaskrtavaci policka a prepinace kresli sdilene pravidlo v `_base.scss` (nestylovat jejich `background`). Navod: seznam trid v SKILL.md.

## 2026-11-17 — 1.0.83+ — varianty produktu v e-shopu

- Nahled barvy ve vyberu varianty ma pod fotkou text hodnoty (`.product-variants__option--image .product-variants__value`); zadna nova trida. V navodu pravidlo, ze se text neskryva.
- "Design a pokrocile" se nemeni. Nove verejne tridy vyberu varianty na detailu produktu (`product-variants`, `__group`, `__legend`, `__options`, `__options--images`, `__option`, `__option--image`, `__option--unavailable`, `__value`, `__thumb`, `__note`, `__status`) a odkaz „Vybrat variantu“ na kartach (`product-variants__pick`). Navod: seznam trid a pravidlo „Tridy variant“ v SKILL.md.

## 2026-11-15 — 1.0.77+ — rozbalovaci prepinac jazyku pri 3+ jazycich

- "Design a pokrocile" se nemeni. Kdyz web ukazuje tri a vice jazyku, je prepinac v hlavicce rozbalovaci seznam: `language-switcher--dropdown` na `<nav>`, tlacitko `language-switcher__toggle` (aktualni jazyk + `language-switcher__chevron`) a seznam `language-switcher__menu` (pozadi `--header-bg`, text `--header-text`); u stylu Vlajka jen vlajky a na `<nav>` trida `language-switcher--flags`. Mobilni menu (`language-switcher--menu`) zustava seznam nazvu. Navod: seznam trid v SKILL.md.

## 2026-11-15 — 1.0.77+ — vlajky a znacka CZ v prepinaci jazyku

- "Design a pokrocile" se nemeni. Web → Nastaveni → Jazyky webu ma u popisu jazyku v prepinaci dalsi volby "Vlajka" a "Vlajka a zkratka"; zkratka cestiny je v prepinaci `CZ` (dosud `CS`). Nova trida `language-switcher__flag` (SVG vlajka 1.5em x 1em uvnitr `language-switcher__link`). Navod: seznam trid v SKILL.md.

## 2026-11-15 — 1.0.75 — prepinac jazyku jen s ostatnimi jazyky

- "Design a pokrocile" se nemeni. Prepinac jazyku (`language-switcher`) ukazuje uz jen odkazy na OSTATNI jazyky: trida `language-switcher__link--current` a `aria-current` u aktualniho jazyka zmizely (vlastni CSS, ktere na ne mirilo, uz nic nenajde). Nove tridy podle umisteni: na desktopu v `.header-tools` za vyhledavanim `language-switcher--header`, pod 1024 px v rozbalovacim menu `language-switcher--menu`; `language-switcher__link` zustava. Pozor na vlastni CSS hlavicky: prepinac rozsiruje `.header-tools` asi o 64 px – rezervu pro ikony nepsat napevno tesne (napr. `padding-right` menu). Navod: seznam trid v SKILL.md.

## 2026-11-14 — 1.0.69 — jazykove verze webu

- "Design a pokrocile" se nemeni. Nova stranka Web → Nastaveni → Jazyky webu (jazyky, vychozi jazyk, prepinac jazyku: zobrazit/skryt, zkratky/nazvy). Pribyly tridy pro vlastni CSS: `language-switcher` (nav v `.header-tools` za vyhledavanim), `language-switcher__link`, `language-switcher__link--current` (aktualni jazyk, `aria-current`). Prepinac se vykresli jen pri dvou a vice zapnutych jazycich. Navod: seznam trid v SKILL.md.

## 2026-11-13 — 1.0.58 — Design webu jako pracovni plocha

- Zadne pole, promenna ani trida se nezmenila. Stranka ma vlevo zalozky (Presety, Barvy, Pismo, Tvary a rozlozeni, Hlavicka a paticka, Sekce webu, Vlastni kod) a vpravo zivy nahled; galerie presetu je prvni zalozka a "Pouzit" se hned projevi v nahledu; zalozka v adrese `?tab=`. Navod: odstavec "Kde to na strance je", zalozka Pismo u Nadpisu a popisku sekci, veta o galerii presetu a rezimu webu.

## 2026-11-10 — bez zmeny verze — Nadpisy a popisky sekci

- Nova skupina **Nadpisy a popisky sekci** (zalozka Typografie a tlacitka): velikost, zarovnani a barva nadpisu sekci hlavni stranky (kategorie, clanky, loga, socialni site, nadpis bloku Caste otazky i na podstrankach), velikost a barva uvodniho textu, stitek nad nadpisem ve slideru (obrys / plny / jen text, barva), velikost a barva popisku karet. Vychozi nadpis = jako nadpis hlavniho slideru (~40 px, normalni vaha, barva textu); drive mela kazda sekce jiny (kategorie velka pismena v doplnkove barve, clanky 20 px na stred, loga sedy). Preset vsechny volby nese, sest zakladnich je ma stejne. Kategorie maji prepinac **Vlastni vzhled nadpisu** — bez nej jejich vlastni pole nadpisu neplati. `--categories-title` a `--logos-carousel-title` bez vlastni barvy padaji na `--section-title-color` (drive `--secondary`). Nove promenne `--section-title-*`, `--section-intro-*`, `--card-text-*`, `--eyebrow-*`, tridy `.section-title`, `.section-intro`, `.actual-articles__title`. Navod: tabulka nastaveni, poradi vyplnovani, seznam promennych a trid, kontrolni seznam.

## 2026-11-10 — bez zmeny verze — slider a panely podle presetu

- Preset nese i **Pozadi pasu s logy** a **Nadpis pasu s logy**; pouziti presetu je vynuluje (barvy se odvodi z palety), driv zustala barva z predchoziho vzhledu. Tlacitka ve snimku slideru maji tvar a velka/mala pismena podle Design → Tlacitka (`--btn-radius`, `--btn-text-transform`). Tlacitko Pozastavit je kulata ikona `.main-slider__pause` ve sloupci sipek, slider nese `data-pause="true"`. Nizky slider (kompaktni podoba, vyska "nizka") roste s textem a dostava `.main-slider--fluid`. Panel ze socialni site (`.social-feed`) ma sirku `.container`; jeho nadpis i nadpis pasu s logy berou typografii z Design → Typografie (`--heading-scale`, `--heading-weight`, `--heading-letter-spacing`), nadpis feedu barvu `--secondary`. Slider v ramecku (`.main-slider--boxed`) ma svisly odstup od sousednich sekci. Navod: veta o presetu a seznam trid v SKILL.md.

## 2026-11-10 — bez zmeny verze — animace obrazku a video ve snimku slideru

- Nastaveni snimku slideru (ne "Design a pokrocile"): video pro pocitac a telefon a animace obrazku (priblizovat, vzdalovat, dokola; smer, sila, delka). Pro vlastni CSS pribyly data-atributy snimku `data-motion`, `data-motion-origin`, `data-motion-strength` a promenne `--slide-motion-duration` (na snimku), `--slide-motion-scale`; obal `.main-slider__media[data-video]` s prvkem `video`. Navod: seznam trid v SKILL.md.

## 2026-11-09 — bez zmeny verze — blok Galerie a zvetsena fotka

- Nastaveni se nemeni; pribyly tridy a promenne, na ktere jde hakovat vlastni CSS: `page-block-gallery__grid`, `page-block-gallery--grid|--masonry|--slider`, `--cols-2` az `--cols-6`, `__card`, `__more`, `__arrows`, `__arrow`, `__pager`, promenne `--gallery-cols`, `--gallery-gap` a `lightbox*` (`__content`, `__image`, `__close`, `__nav`, `__nav--prev`, `__nav--next`, `__info`, `__counter`, `__caption`, `__hint`). Galerie produktu a sluzby pouziva stejnou zvetsenou fotku (tlacitka sipek jsou kolecka 44 px). Navod: seznam trid v SKILL.md.

## 2026-11-09 — bez zmeny verze — sirka textoveho sloupce

- `--column-width` z vlastniho CSS (`:root { --column-width: 48rem !important; }`) uz plati i na detailu stranky a clanku, pokud stranka nema vlastni "Sirku obsahu". Hodnoty voleb Uzsi/Sirsi pro cely web sjednoceny se stranku (34rem / 56rem, driv 36rem / 54rem jen v `:root`, na webu se neprojevovaly). Zivy nahled ukazuje sirku textu, ne celeho obsahu.
- Navod: poznamka u `--column-width` v seznamu promennych.

## 2026-11-08 — bez zmeny verze — pravni odkazy v paticce

- Spodni lista paticky: "Odstoupeni od smlouvy" zustava viditelny odkaz, "Nahlasit nezakonny obsah" a "Nastaveni cookies" jsou v rozbalovaci nabidce pod tlacitkem "Pravni informace". Nove tridy `.footer-legal`, `.footer-legal__withdraw`, `.footer-legal__toggle`, `.footer-legal__list`; trida `.footer-cookie` na odkazech zustava.
- Navod: tridy doplneny do seznamu v casti o vlastnim CSS.

## 2026-11-08 — bez zmeny verze — merici kody az po souhlasu

- Nove pole "Merici kody (spusti se az po souhlasu)" pod Vlastnim JS v "Vlastni kod". Web ho spusti az po souhlasu s analytikou v cookie liste a predtim oznaci formularova pole jako soukroma pro nahravani relaci. Neni soucasti presetu. Google Analytics a sledovani navstev uz se ani s vypnutou vlastni listou nespusti bez souhlasu (lista tretich stran ho hlasi pres `window.maddoConsent.set`).
- Navod: v casti 5 (Vlastni JS) pribyla poznamka, ze merici kody patri do noveho pole.

## 2026-11-06 — bez zmeny verze — sirka clanku a stranek, klidnejsi vychozi texty

- "Sirka obsahu" ted u clanku i stranek opravdu plati (vychozi 42rem). U stranky omezuje jen text, ostatni bloky zustavaji v plne sirce. Stranka s vlastnim sirokym HTML v textu potrebuje "Sirsi" nebo "Pres celou sirku". Sablona uz sama nepise velkymi pismeny hlavni menu, nadpisy paticky, stitky a popisky; kdo je chce, nastavi `text-transform` ve vlastnim CSS. Nazvy trid a promennych se nemeni, navod zustava platny.

## 2026-11-06 — bez zmeny verze — jednotny vzhled zaskrtavatek a prepinacu

- Nastaveni vzhledu se nemeni. Zaskrtavatka a prepinace kresli jedno pravidlo v zakladnich stylech: ramecek `currentColor`, vypln `--primary`, znacka `--on-primary`, velikost 20 px. `accent-color` na ne neplati.
- Navod: v casti o vlastnim CSS pribyla poznamka, jak je prebit.

## 2026-10-20 — bez zmeny verze — presety vzhledu v menu

- Nastaveni vzhledu se nemeni (zadne nove pole ani hodnota). Presety maji polozku **Presety vzhledu** v menu **Web → Vzhled** a tlacitko **Pouzit v Designu**, ktere vyplni formular na strance Design webu (ulozi se az tlacitkem Ulozit).
- Navod: v casti o galerii presetu pribyla jedna veta o teto polozce menu.

## 2026-10-20 — bez zmeny verze — premenovani cest v menu administrace

- Nastaveni vzhledu se nemeni (zadne nove pole ani hodnota). Stranka se jmenuje **Design webu** a je v menu **Web → Vzhled → Design webu** (drive "Vzhled webu → Design a pokrocile").
- Navod: cesty v menu opraveny (Menu, Top banner → Web → Vzhled; Vyskakovaci okna → Web → Marketing).

## 2026-10-19 — bez zmeny verze — sekce Registrace na webinar a zamcena stranka

- Nastaveni vzhledu ("Design a pokrocile") se nemeni (zadne nove pole).
- Navod: nove verejne tridy `block-webinar` + prvky `__*` a `members-locked` + `__actions` (kapitola 4 +
  "Uzitecne tridy" v administraci). Tridy jsou verejne API — neprejmenovavat.

## 2026-10-18 — bez zmeny verze — sekce Pokladna

- Nastaveni vzhledu ("Design a pokrocile") se nemeni (zadne nove pole).
- Navod: nove verejne tridy `block-checkout` a jeho prvky `__*` (kapitola 4 + "Uzitecne
  tridy" v administraci); formular uvnitr ma stejne tridy jako pokladna e-shopu.

## 2026-10-16 — bez zmeny verze — sekce prodejni stranky

- Nastaveni vzhledu ("Design a pokrocile") se nemeni (zadne nove pole); sekce
  nemaji vlastni barvy, bere je preset pres `backgroundStyle` (zdedit / zakladni /
  panel / hlavni barva / obrazek).
- Navod: nove verejne tridy `block-hero`, `block-benefits`, `block-pricing`,
  `block-faq`, `block-testimonials`, `block-countdown`, `block-product-card`,
  `block-funnel-cta` a jejich prvky `__*` (seznam v kapitole 4); stejny seznam je
  v administraci u "Uzitecne tridy". Tridy jsou verejne API — neprejmenovavat.

## 2026-10-15 — bez zmeny verze — nastaveni projektu pres prohlizec

- Nastaveni vzhledu ("Design a pokrocile") se nemeni (zadne nove pole).
- Navod: nova sekce 11 „Nastaveni projektu pres prohlizec“ — tabulka
  nastaveni → misto na webu → past (titulek hlavni stranky bez Popisu bere
  nadpis prvniho snimku, Meta titulek produktu nahrazuje nazev, vlastni
  nazev socialni site = pristupny nazev ikony, menu „Obchod“ rozbaluje i
  zkusebni kategorie, zkusebni vyskakovaci okno „hned/pokazde“), konzolova
  kontrola titulku/menu/ikon a tri veci, ktere administrace neoveri sama.
  Dalsi radek: Presmerovani a Chybejici stranky (404) — kdy se pravidlo pouzije, jak overit `curl -sI`, automaticka
  pravidla po zmene slugu.
  Po pruchodu adminem doplneny radky: text tlacitka prezentacniho produktu
  („Mam zajem“ vs. „Poptat“ podle poptavek) a mapa hlavni stranky jako
  jediny zdroj skutecneho poradi sekci.
- Napoveda editora opravena podle skutecneho chovani webu: Meta titulek
  produktu se pouziva; vycet deseti podob kategorii je uplny; titulek
  hlavni stranky ma popsany fallback.

## 2026-10-14 — bez zmeny verze — panely ze socialnich siti

- Nastaveni vzhledu ("Design a pokrocile") se nemeni (zadne nove pole).
  Novy obsah *Web → Vzhled webu → Panely ze socialnich siti* ukazuje na webu
  karty s poslednimi prispevky (YouTube, GitHub).
- Nove CSS hacky: `.social-feed` (+ `--grid`, `--row`), `.social-feed__header`,
  `__intro`, `__list`, `__item`, `__link`, `__media`, `__badge`, `__title`,
  `__text`, `__meta`, `__follow`; atributy `data-platform`, `data-aspect`
  (`square|portrait|landscape`), `data-kind`. Stavajici tridy se nemeni.

## 2026-10-14 — bez zmeny verze — hodnoceni produktu v e-shopu

- Nastaveni vzhledu ("Design a pokrocile") se nemeni. V Nastaveni obchodu
  je nova sekce *Hodnoceni* (prepinac *Zapnout hodnoceni*, vyzvy e-mailem,
  text *Jak overujeme hodnoceni*); kdyz je zapnuta, web ukaze hvezdicky na
  kartach a v jidelnim listku, sekci Hodnoceni na detailu produktu, stranku
  hodnoceni objednavky a stranku *Moje hodnoceni* v uctu.
- Nove CSS hacky: `.rating-stars` (+ `--compact`, `__star`, `__text`),
  `.restaurant-dish__rating`, `.reviews-section`, `.reviews-summary`
  (+ `__score`, `__average`, `__distribution`, `__label`, `__bar`, `__fill`),
  `.reviews-verification`, `.reviews-sort`, `.reviews`, `.reviews-more`,
  `.reviews-empty`, `.review` (+ `__head`, `__author`, `__date`, `__verified`,
  `__text`, `__reply`, `__reply-title`, `__reply-text`, `__actions`,
  `__confirm`, `__confirm-text`), `.review-page`, `.review-items`,
  `.review-item` (+ `__note`), `.review-form` (+ `__count`, `__check`,
  `__thanks`), `.rating-input` (+ `__stars`, `__option`, `__radio`, `__star`),
  `.my-reviews` (+ `__back`, `__list`, `__pages`).
  Stavajici tridy se nemeni.
- Navod: seznam trid rozsiren, pridano pravidlo o tridach hodnoceni (jen pri
  zapnutych hodnocenich, `!important`, barva hvezdicek pres `color`, nikdy
  `--primary`; text o overovani a stitek „Overeny nakup“ neskryvat).

## 2026-10-14 — bez zmeny verze — poptavky v e-shopu

- Nastaveni vzhledu ("Design a pokrocile") se nemeni. V Nastaveni obchodu
  je nova sekce *Poptavky* (prepinac *Zapnout poptavky*, pole formulare);
  kdyz je zapnuta, web ukaze u prezentacnich produktu tlacitko *Poptat* a
  *+ Do poptavky*, v hlavicce ikonu s poctem polozek (kdykoli je ulozeny
  seznam neprazdny), v kosiku pruh a okno s formularem.
- Nove CSS hacky: `.inquiry-actions` (+ `--after-cart`), `.inquiry-button`,
  `.inquiry-add`, `.inquiry-count`, `.icon-btn--inquiry`, `.inquiry-dialog`
  (+ `__head`, `__close`, `__action`, `__done`, `__skeleton`),
  `.inquiry-items` (+ `__row`, `__image`, `__name`, `__qty`, `__remove`),
  `.inquiry-form` (+ `__field`, `__consent`, `__error`, `__note`,
  `__policy`, `__submit`), `.inquiry-strip` (+ `__btn`), `.inquiry-page`
  (+ `__thanks`).
  Stavajici tridy se nemeni.
- Navod: seznam trid rozsiren, pridano pravidlo o tridach poptavek (jen pri
  zapnutych poptavkach, `!important`, barva tlacitek nikdy z `--primary`).

## 2026-10-13 — bez zmeny verze — oblibene v e-shopu

- Nastaveni vzhledu ("Design a pokrocile") se nemeni. V Nastaveni obchodu
  je nove prepinac *Oblibene pro prihlasene zakazniky*; kdyz je zapnuty,
  web ukaze srdicko u produktu a jidel, pocet oblibenych v hlavicce a v
  zakaznickem uctu stranku Oblibene s ulozenymi objednavkami.
- Nove CSS hacky: `.favorite-toggle`, `.favorite-toggle--active`,
  `.favorites-count`, `.product-card__favorite`, `.favorites-strip`,
  `.favorites-list`, `.saved-order`. Stavajici tridy se nemeni.
- Navod: seznam trid rozsiren, pridano pravidlo o tridach oblibenych (jen
  pri zapnutem prepinaci, `!important`, barva srdicka nikdy z `--primary`).

## 2026-10-13 — bez zmeny verze — vic slideru, CTA bannery

- Nastaveni vzhledu ("Design a pokrocile") se nemeni; volba *Rozlozeni →
  Hlavni slider* zustava vychozi podobou. **Hlavni slider** je nove
  **Slidery a bannery**: slideru muze byt vic, kazdy s vlastni podobou
  (pretlaci preset), vyskou, zarizenim a umistenim (hlavni stranka,
  nad/pod obsahem vybranych stranek). Snimek umi obrazek vedle textu, snimek
  bez obrazku, panel pod textem, styl tlacitka a druhe tlacitko.
- Nove CSS hacky: `.main-slider__eyebrow`, `.main-slider__actions`,
  `.main-slider__button--primary|outline|secondary|standard`,
  `.main-slider--fluid`, `.main-slider--height-*`, `.main-slider--devices-*`,
  data-atributy snimku (`data-image-layout`, `data-panel`, `data-color`,
  `data-overlay`, `data-width`, `data-fit`, `data-focus`) a promenne
  `--slide-bg`/`--slide-fg`. Stavajici tridy se nemeni.
- Navod: sekce "Umi, ale NE tady" doplnena o Slidery a bannery, seznam trid
  a promennych rozsireny.

## 2026-10-12 — bez zmeny verze — skupina Hlavni stranka v menu webu

- V nastaveni vzhledu se nic nemeni (pole, presety ani CSS tridy webu).
  V menu administrace pod **Web** jsou Hlavni slider, Kategorie na hlavni
  strance, Aktualni clanky a Logo carousel nove ve skupine **Hlavni stranka**;
  **Design a pokrocile** zustava ve **Vzhled webu**.
- Navod: cesty ke Kategoriim na hlavni strance a Logo carouselu upravene na
  **Web → Hlavni stranka → …**.

## 2026-10-11 — 1.0.435 — tridy rezimu restaurace

- V nastaveni vzhledu se nic nemeni. E-shop dostal rezim restaurace (jidelni
  listek, okno voleb, pokladna) s novymi tridami `restaurant-*`, na ktere jde
  navazat ve **Vlastnim CSS**; v administraci pribyl radek mezi uzitecnymi
  tridami pod editorem.
- Navod: seznam trid doplnen o `restaurant-*` a poznamku, ze tyto tridy
  potrebuji `!important`.

## 2026-10-09 — bez zmeny verze — Google @import ve vlastnim CSS

- Platforma uz `@import` z Google Fonts ve **Vlastnim CSS** neposila navstevnikum:
  prevede ho na lokalni pismo (jen 12 pisem ze seznamu), ostatni rodiny zahodi.
  Do navodu pridano pravidlo: nepouzivej `@import` z Googlu, pouzij pole Pismo.

## 2026-10-08 — 1.0.416 — pismo jen z pevneho seznamu

- Pole **Google Font pro text / pro nadpisy** se jmenuji **Pismo pro text /
  pro nadpisy** a misto volneho textu nabizi vyber z 12 pisem (Inter, Roboto,
  Open Sans, Montserrat, Nunito, Outfit, Source Sans 3, Work Sans, IBM Plex
  Sans, Playfair Display, Merriweather, IBM Plex Mono). Servirovana jsou z
  vlastniho serveru, ne z Googlu (GDPR). Ulozena hodnota mimo seznam se na
  webu ignoruje (systemove pismo); preset s takovou hodnotou ji pri nacteni
  zahodi. Zivy nahled v administraci ukazuje nahradni pismo.
- Navod: tabulka nastaveni, poradi vyplnovani a zakaz `@import` upraveny.

## 2026-09-10 — 1.0.37 — vyskakovaci okna s vyzvou k akci

- Nova sekce "Web → Vzhled webu → Vyskakovaci okna". Okno se spousti podle
  casu, odrolovani, odchodu ze stranky nebo necinnosti; ma podobu okna,
  listy nebo vysunuti z rohu.
- **Barvy okna se nenastavuji u okna** — bere si je z promennych vzhledu:
  `--color-bg-1` (podklad), `--color-text` / `--color-text-light` (text),
  `--border-color`, `--card-radius`, `--shadow-card` (stin),
  `--background-modal` (ztmaveni stranky), `--on-overlay` (text nad fotkou),
  `--font-heading` a tlacitka z `.btn`/`.btn--primary`. Preset vzhledu je
  tedy nese vcetne stylu stinu „zadny".
- Navod: do seznamu napojitelnych trid pribyly `.site-modal`,
  `.site-modal__dialog`, `.site-modal__heading`, `.site-modal__body`,
  `.site-modal__actions` a `.site-modal__close`.

## 2026-09-10 — 1.0.37 — socialni site jsou seznam s vlastnim poradim

- Nastaveni "Web → Socialni site" uz neni pevna sestice poli (Facebook, X,
  YouTube, LinkedIn, GitHub, Instagram), ale **seznam odkazu, ktery si
  editor sklada sam**: 58 siti v sesti skupinach (vcetne e-mailu, telefonu,
  RSS a vlastniho odkazu), sit se v poli vyhledava psanim a **poradi polozek
  je poradi ikon v paticce** (pretazenim nebo sipkami).
- Netyka se stranky "Design a pokrocile" — presety vzhledu tohle nastaveni
  nenesou a nikdy nenesly (jsou to odkazy, tedy obsah, ne vzhled).
- Navod: do seznamu napojitelnych trid pribyly `.social-links`
  a `.social-links__link` (ikony siti v paticce). Zanikla trida
  `.footer-instagram` — nebyla mezi dokumentovanymi tridami, ale kdo si na
  ni vlastni CSS napojil, musi ho prepsat na `.social-links__link`.

## 2026-09-08 — 1.0.37 — prehlednejsi formular kategorii a priznakovych sekci

- Volby pohybu podle rozlozeni a automatiky, text nadpisu vedle typografie,
  srozumitelnejsi popisky; navod doplnen o poradi zalozek a uchovani hodnot.

## 2026-09-08 — 1.0.37 — sipky ovladani jsou ikony, ne znaky

- Sipky u **hlavniho slideru**, u sekce kategorii i u priznakove sekce uz
  nejsou typograficke znaky „‹" a „›" (to jsou uvozovky, ne sipky — kazde
  pismo je kresli jinak silne i jinak vysoke), ale **SVG ikona
  v `currentColor`**. Nove napojitelne tridy: `.main-slider__chevron`,
  `.home-categories__chevron`, `.product-flag-carousel__chevron`.
- Tlacitka maji obrys v `currentColor` misto `--border-color`. Je to
  nutnost: na nekterych paletach se `--color-surface` trefi presne do pozadi
  sekce (namereno 1,00) a vypln tlacitka zmizi — obrys a ikona pak nesou
  cely ovladaci prvek.
- Vlastnimu CSS, ktere menilo `font-size` sipek, uz se neni ceho chytit;
  velikost ikony se ridi `width`/`height` na `__chevron`.
- **Na dotykovych zarizenich se sipky slideru skryvaji** a listuje se
  prstem (slider dotyk driv neumel vubec). Rozhoduje druh ukazatele, ne
  sirka okna — uzke okno na desktopu prst nema, takze tam sipky zustavaji.
- **Obsah snimku slideru uhyba sipkam.** Sipky leži pres obsah, takze
  prekryvaly zacatek nadpisu (zarovnani doleva) nebo tlacitka (doprava).
  Vodorovne odsazeni obsahu se ted dopocita ze sirky sipky — jen kdyz sipky
  opravdu jsou. Nove promenne `--slider-arrow-size` a
  `--slider-arrow-inset`: kdyz je prepises vlastnim CSS, odsazeni obsahu se
  prizpusobi samo.

## 2026-09-08 — 1.0.37 — podoby priznakove sekce v e-shopu

- **Priznakova sekce e-shopu** (`[super-shop flag="..."]` v textu stranky)
  dostala tychz osm podob a tataz nastaveni jako sekce kategorii — ale na
  SVE strance: "Obchod → Nastaveni → Design a pokrocile nastaveni", ve trech
  zalozkach (zobrazeni / nadpis / pohyb).
- Do navodu to patri jen jako odkaz: je to **jina stranka** nez "Vzhled webu
  → Design a pokrocile", o ktere je tenhle navod, a **preset vzhledu tahle
  nastaveni nenese** (Super-shop vlastni presety nema).
- Tridy pro vlastni CSS zustaly (`.product-flag-carousel`,
  `__title`, `__card`); pribyly `__item`, `__media`, `__track`, `__stage`,
  `__dots`, `__light`.

## 2026-09-08 — 1.0.37 — podoby sekce kategorii

- **"Kategorie na hlavni strance" v "Rozlozeni casti webu" ma misto tri podob
  osm**: k Dlazdicim, Kartam a Vodorovnemu posouvani pribyly *Motion carousel*
  (plynuly nekonecny posun), *Motion dlazdice* (prekryvajici se dlazdice
  v plynulem posunu), *Reflektor* (velka dlazdice + nahledy), *Coverflow*
  (prostorove karty) a *Mozaika* (nesoumerna mrizka). Pole zustava soucasti
  presetu, takze nove hodnoty se prenasi exportem/importem.
- **Cast nastaveni vzhledu teto sekce je nove MIMO Design** — na strance
  "Vzhled webu → Kategorie na hlavni strance": sirka bloku v pixelech,
  zarovnani bloku, vodorovne zarovnani obsahu, pocet dlazdic v rade, mezera,
  pomer stran, efekt pri najeti mysi, nastaveni nadpisu sekce a chovani
  pohybu. **Preset tohle nenese** (je to obsah/chovani sekce). Volba
  *Zobrazit na strance jako* tam navic muze pretlacit hodnotu z presetu;
  vychozi "Prevzit z nastaveni vzhledu" ji nechava presetu.
- **Efekt pri najeti mysi** (vcetne *Svetelneho paprsku* — odlesk sledujici
  kurzor plus prostorovy naklon karty) uz neni duvod psat vlastni CSS.
- Barvy sekce se **nemeni** — dal patri do "Barvy sekci"
  (`--categories-bg`, `--categories-title`).
- Nazvy trid pro vlastni CSS zustaly beze zmeny (`.home-categories__card`,
  `__title`, `__grid`, `__item`, `__overlay`); pribyly `__viewport`,
  `__track`, `__stage`, `__thumb`, `__arrow`, `__dot`.

## 2026-09-03 — 1.0.29 — barvy pasu s logy

- **Pribyl pas s logy partneru ("Logo carousel")** jako dalsi sekce hlavni
  stranky. Sam se nastavuje mimo Design — ve "Vzhled webu → Logo carousel"
  (obsah, rychlost, poradi na hlavni strance) — ale jeho **barvy patri sem**,
  do "Design a pokrocile → Barvy sekci", stejne jako u ostatnich sekci.
- **Dve nova pole**: *Pozadi pasu s logy* (prazdne = pruhledne, prosvita
  pozadi webu — na rozdil od ostatnich sekci se NEDOPOCITAVA z palety) a
  *Nadpis pasu s logy* (prazdne = doplnkova barva webu; uplatni se jen kdyz
  je nadpis vubec vyplneny).
- **Dve nove CSS promenne** k napojeni vlastniho CSS:
  `--logos-carousel-bg`, `--logos-carousel-title`.
- Obe pole jsou soucasti presetu i ziveho nahledu.

## 2026-09-02 — 1.0.25 — aktivni preset, vyhledavaci pole, strisska v menu

- **Galerie presetu ukazuje, ktery je nastaveny.** Karta odpovidajici
  soucasnym hodnotam ma odznak „Aktivni" a zvyrazneny ramecek, nad galerii
  je radek s nazvem. Odvozuje se **porovnanim hodnot**, ne ulozenym odkazem:
  po rucni uprave odznak zmizi a radek rekne, ze nastaveni neodpovida zadnemu
  presetu. Praktik: po prenosu presetu mezi projekty je hned videt, jestli
  se opravdu pouzil cely.
- **Zaobleni formularovych poli se ridi „Zaoblenim tlacitek".** Drive bylo
  napevno 6 px, takze hranaty preset mel hranata tlacitka a zaoblena pole.
  Kdo si to srovnaval vlastnim CSS (`input { border-radius: 0 !important }`),
  uz to nepotrebuje.
- **Vyhledavaci pole v hlavicce** je jeden ovladaci prvek — lupa, text,
  krizek na vymazani a odesilaci tlacitko v jednom ramecku, s viditelnym
  fokusem. Barvy bere z „Tlumene pole / Okraj pole / Fokus pole", zaobleni
  ze „Zaobleni tlacitek".
- **Strisska nad aktivni polozkou menu** se kreslila u vsech variant
  „Zvyrazneni polozky menu", i kdyz bylo zvolene podtrzeni nebo pilulka.
  Ted patri jen variante „strisska".
- **Vyhledavaci panel na mobilu ustrelil mimo obrazovku.** Pozicoval se
  proti ikone lupy u praveho okraje hlavicky, takze ho `right: 0` vytahl
  celou svou sirkou (az 420 px) doleva. Resenim nebylo panel zuzit, ale
  zmenit jeho obal: bez `position: relative` na `.search-box` se
  containing blockem stane sama hlavicka (je `sticky`) a panel se da
  roztahnout na jeji sirku s okraji.
- **Newsletter nemel jedinou media query.** Na telefonu drzel rozvrzeni pro
  sirokou plochu: „pilulka" kolem pole i tlacitka pocita s jednim radkem, po
  zalomeni v ni tlacitko viselo nalevo v prazdnem boxu; tri vyhody se lamaly
  2 + 1. Pod 640 px je ted pole a tlacitko dva samostatne prvky na plnou
  sirku a vyhody drzi mrizka o tri stejnych sloupcich.
- **Responzivita: tri opravy, zadna z nich v presetu.** Audit na 375 px
  ukazal vodorovne scrollovani cele stranky; sla za tim tri nezavisle
  priciny, vsechny mimo nastaveni vzhledu. (1) Nazev webu v hlavicce mel
  `white-space: nowrap` a polozka mrizky vychozi `min-width: auto`, takze
  se sloupec nesmel zmensit a vytlacil ikony mimo obrazovku — delsi nazev
  to spustil na kterekoliv palete. (2) Radek odberu novinek se nezalamoval
  a vstup se neumel zmensit, takze tlacitko vyjelo ven. (3) Vlozeny kus
  HTML z predlohy v rich-textu nese vlastni, NEUPLNY build utilit — chybi
  v nem `flex-col`, takze se blok na telefonu nezalomil do sloupce. Prvni
  dve jsou opravene v sablone, u treti pribyla dorovnavka pod 640 px plus
  pojistka, aby pretekajici obsah orizl blok misto cele stranky.
  **Presety same o sobe responzivitu nelamou** — zadny z nich nedefinuje
  rozvrzeni ani pevne rozmery.
- **Pocitadlo kusu na ikone kosiku** melo resenou jen citelnost cislice
  (`--on-primary` vuci `--primary`), ne uz viditelnost odznaku vuci
  hlavicce. Kdyz se hlavni barva trefila do barvy hlavicky, odznak zmizel
  uplne. Ted ma prstenec v barve textu hlavicky — ta je proti pozadi
  hlavicky citelna z definice, jinak by neslo precist menu. Nejhorsi
  pripad napric presety je 3,16:1, tedy nad hranici 3:1 pro netextove
  prvky. Neni k tomu potreba zadne vlastni CSS.
- **UX stranky „Design a pokrocile":** galerie presetu je nove **sbalena**
  (tlacitko „Rozbalit presety"), protoze se trinacti presety zabirala celou
  prvni obrazovku a k polim se slo dostat jen scrollem. Zivy nahled jde
  taky sbalit. Obe volby si stranka pamatuje. **„Svetly / tmavy rezim"**
  se presunul z prvni polozky mezi barvami do vlastni sekce **„Rezim webu"**
  nad nimi — neni to barva, ale prepinac, ktery teprve rozhoduje, jak se
  ze zadanych barev dopocitaji odstiny.
- **Striska u polozky s podnabidkou** se kreslila na `.menu-item::after` —
  jenze ten uz si bere varianta menu „podtrzeni" na samotnou linku. Jeden
  prvek ma jen jedno `::after`, takze se obe pravidla slila do jednoho
  utvaru (vypln a absolutni pozice z podtrzeni, okraje a rotace ze
  strisky) a misto strisky byl pod odkazem plny kosoctverec. Striska ma
  ted vlastni prvek (tlacitko `.open-submenu`, ktere sablona stejne
  vykresluje kvuli ovladani), stoji vpravo od popisku, v klidu miri
  doprava a tlumene, po najeti mysi i pri klavesnicovem fokusu se otoci
  dolu a zesili.
- Do pravidel pro vlastni CSS pribyly tri pasti zjistene na realnem
  presetu: `::before` na polozce menu je flex polozka (vlastni
  `margin-right` se scita s `gap`em a ozdoba se odtrhne), male kolecko se
  ma delat vyplni misto 1px obrysu (jinak se jevi hranate) a aktivni
  polozka se pozna pres `li[aria-current='page']`, ne pres `.is-active`.
- Vychozi styly formularovych poli uz **neprebijeji** styl konkretni
  komponenty (selektor je v `:where()`, tedy s nulovou vahou). Tyka se to
  jen sablony, ne vlastniho CSS z administrace — to se vklada
  s `!important` a ma prednost jako dosud.

## 2026-09-02 — 1.0.25 — barva textu na barevnych plochach, citelnost prubehu nakupu

Druhy pruchod auditem, tentokrat kosik, pokladna, rezervace a ucet:

- Nove pole **Barva textu na barevnych plochach** (`--on-primary`). Drive
  se odvozovala jen ze Svetleho/tmaveho rezimu, takze svetla hlavni barva
  (mentolova, kremova) dostala bily popisek i bilou ikonu lupy. Prazdne
  pole = dopocita se ze svetlosti hlavni barvy, vyplnene ji prebije.
- **Stavove barvy jako text** maji vlastni odstiny (`--success-text`,
  `--danger-text`, `--warning-accent`), ktere se michaji k barve textu
  stranky. Plocha odznaku a text na pozadi stranky uz nejsou tataz barva —
  "doprava zdarma" nebo "neni skladem" drive spadly na zadratovanou zelenou
  a cervenou bez ohledu na paletu.
- **Popisky formularovych poli** v pokladne a v rezervacni pokladne byly
  tlumenou barvou; ted maji plnou barvu textu. Tlumena zustava poznamkam.
- **Vychozi tlumeny text** ma kryti 78 % misto 65 % — na vyrazne barevnem
  pozadi drive spadl pod citelny kontrast. Vlastni hodnota z pole
  "Tlumeny text" ma prednost jako dosud.
- Panely a odstiny v kosiku, pokladne, rezervacich a uctu prestaly pouzivat
  neutralni sedou skalu tam, kde myslely "panel" nebo "vedlejsi text" —
  sedá se ridi jen Svetlym/tmavym rezimem a paletu nikdy nesledovala.

Pozor na strop palety: kdyz je pozadi stranky syta barva (terakota),
zadny text na nem nedosahne kontrastu 4,5:1 — ani cistě bily. Kontrola
kontrastu v adminu to ukaze; resenim je svetlejsi pozadi, ne dalsi ladeni
odstinu textu.

## 2026-09-02 — 1.0.25 — stavove barvy a formularova pole

Audit vsech stranek webu (blog, clanek, stranka, rezervace, produkt, kosik,
pokladna, ucet) hledal misto, ktere nejde nastavit z administrace:

- **Formularova pole** se ridila paletou jen ve trech vyjmenovanych tridach.
  Vsude jinde (vyhledavani v hlavicce, filtry v katalogu, pokladna, rezervace,
  reklamace, ucet) spadla na vychozi vzhled prohlizece — na tmavem webu
  svetle pismo na bile. Ted plati globalne vcetne placeholderu a zaskrtavatek.
- **Stavove barvy** (skladem / posledni kusy / neni skladem, validace,
  stavy objednavek) byly zadratovane. Nova skupina **Stavove barvy**
  v zalozce Barvy; odstiny se dopocitaji.
- Drobnosti bez tokenu: sipky a tecky slideru, lista kosiku v katalogu,
  text nad fotkou v blocich stranky.

## 2026-09-02 — 1.0.25 — prvni vydani

Navod vznikl po dvou realnych prenosech vzhledu z externich predloh
(tmava "Aether", svetla "Portfolio"). Zachycuje stav nastaveni vzhledu
po tehle sade zmen:

- prepinac **Svetly / tmavy rezim** (`colorScheme`) — prepina odvozene
  odstiny, ktere nejdou zadat barvou (podklad karet a poli, odstiny pozadi,
  barva textu na barevnych plochach),
- **kontrola kontrastu** pod kazdym barevnym polem,
- **Google Font pro text / pro nadpisy** — vlastni pismo bez zasahu do kodu,
- **Barvy sekci** — sekce kategorii a newsletter (pruh, panel, text,
  zvyrazneni) maji vlastni barvy,
- zivy nahled ukazuje i **vlastni CSS** (bezi v izolovanem ramu se
  skutecnymi tridami webu); vlastni JS se v nem zamerne nespousti,
- presety jde **prepsat, smazat, exportovat a importovat** a nesou
  **i vlastni CSS/JS**,
- pod editorem vlastniho kodu je **pocitadlo radku a velikosti** a
  **rozbalovaci seznam promennych a trid**, na ktere se lze napojit.

## 2026-09-08 — 1.0.37 — motion workbench

Přidány varianty flip/orbit, rychlé volby, vrácení a ukázka pohybu. Návod doplněn o jejich ovládání.

## 2026-09-09 — 1.0.37 — dokončení náhledu pohybu

Náhled kategorií používá jejich skutečné obrázky, názvy a počet. Přibylo přepínání oběma směry a pauza při ovládání klávesnicí.


- 2026-09-09 · platforma 0.1.0: Kategorie mají volitelný HTML CTA blok vlevo/vpravo; návod doplňuje editor, mobilní pořadí a CSS třídy.
