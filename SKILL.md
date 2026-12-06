---
name: web-design-from-reference
description: Nastaveni vzhledu webu podle designove predlohy pres administraci (Vzhled → Design webu) — barvy, pismo, tvary, vlastni CSS/JS a presety, bez zasahu do kodu. Use when someone hands over a design reference (HTML/iframe, tokens file, screenshot) for a site built on this platform and wants it restyled through the admin panel.
---

# Nastaveni vzhledu webu podle predlohy

Prenes vzhled z dodane predlohy do **nastaveni v administraci** — ne do kodu.
Vysledek musi jit vratit jednim kliknutim a prenest na jiny web.

Plati pro weby postavene na teto platforme (administrace Strapi, sekce
**Web → Vzhled → Design webu**). Nic z toho nevyzaduje pristup
k repozitari ani nasazovani.

---

## 0. Cti predlohu spravne — token blok casto lze

Exporty z generatoru designu (Neuform, Figma pluginy apod.) maji nahore YAML
hlavicku s `colors:` a pod ni HTML. **Ty dva zdroje si casto odporuji.**
Realne pripady z praxe:

| Hlavicka tvrdila | HTML ve skutecnosti bylo |
|---|---|
| svetle pozadi `#EEF8F4` | tmave, `#040607` |
| tmave schema + fialovy akcent | svetle, ciste neutralni, zadna fialova |

Soubory samy obvykle pisou *"Use the attached HTML reference as the source of
truth"*. **Ridi se HTML.** Hlavicku ber jako napovedu k pojmenovani roli
(co je plocha, co text, co akcent), ne k hodnotam.

Nez zacnes, urci **z HTML**:

- **svetly nebo tmavy rezim** (barva pozadi a hlavni plochy),
- **paletu** — pozadi / plocha / text / tlumeny text / linky / akcent,
- **tvary** — radiusy (casto 0) a stiny (casto zadne, jen vlasove linky),
- **pismo** — zvlast pro nadpisy, bezny text a technicke mikropopisky,
- **signaturu** — jedna vec, podle ktere se predloha pozna (rohove znacky,
  prstenec kolem tlacitka, mrizka na pozadi, mono stitky, sklo).

Kdyz jdes proti hlavicce, rekni to nahlas a proc.

---

## 1. Zaloha jako prvni krok

Na strance **Design webu** → tlacitko **Ulozit jako vlastni preset** →
pojmenuj `Zaloha pred <nazev vzhledu>`.

Preset nese barvy (od 2026-11-10 i barvy pasu s logy), pismo, rozlozeni **i vlastni CSS/JS**, takze je to uplny
navrat do puvodniho stavu. Bez tohohle kroku nezacinej.

---

## 2. Co umi nastaveni a co uz patri do vlastniho CSS

### Umi nastaveni (a proto to do CSS nepis)

**Kde to na strance je (od 2026-12-03):** nahore ctyri zalozky. **Sablony** = galerie presetu. **Zaklad** = dvanact hlavnich voleb (rezim, hlavni / doplnkova barva, pozadi, text, pismo nadpisu a textu, velikost nadpisu, zaobleni tlacitek a karet, sirka obsahu, mezery mezi sekcemi). **Doladit** = vsechny skupiny z tabulky nize jako rozbalovaci sekce (otevrena je nejvys jedna). **Vlastni kod** = CSS/JS a seznam promennych. Vpravo zivy nahled (pod 1080 px tlacitko "Nahled a napoveda"). **Pozor na Zaklad:** zmena barvy tam prebarvi i pole stejneho druhu (plocha s plochou, text s textem; barva znacky plochy a zvyrazneni), ktera mela stejnou barvu, a nikdy jine pole Zakladu (pod polem se ukaze kolik); kdyz chces zmenit jen jedno pole, udelej to v Doladit. Pri prepisu podle predlohy proto nejdriv Zaklad, potom Doladit. Aktualni zalozka je v adrese (`?tab=basic`, `?tab=advanced`); stare adresy (`?tab=colors`) otevrou odpovidajici skupinu v Doladit. Nezverejnene zmeny maji na zalozce i u skupiny tecku. **Navrh a Zverejnit (od 2026-12-03):** kazda zmena na teto strance se do vteriny sama ulozi jako navrh a web se zmeni az tlacitkem **Zverejnit** (v zahlavi do te doby sviti "Navrh neni zverejnen"). Navrh je jeden pro cely web a prezije zavreni stranky. **Zpet / Znovu** vraci kroky od otevreni stranky, **Zahodit navrh** vrati formular ke zverejnenemu vzhledu, **Vratit predchozi vzhled** (po zverejneni) nacte do navrhu hodnoty pred poslednim zverejnenim. Pri praci podle predlohy tedy: vypln, zkontroluj nahled, a az nakonec Zverejnit.

| Skupina | Co lze nastavit |
|---|---|
| Barvy | hlavni / doplnkova / akcentni barva (akcentni barvi jen grafiku: hvezdicky hodnoceni v referencich, linku u citace, ramecek zvyrazneneho tarifu – nikdy text), pozadi, text, tlumeny text, panely, okraje, prechody (gradienty) |
| Barvy | **Svetly / tmavy rezim** — prepina odstiny, ktere nejdou zadat barvou: podklad karet a formularovych poli, odvozene odstiny pozadi, barvu textu na barevnych plochach |
| Barvy sekci | hlavicka, paticka, spodni lista, sekce kategorii, pas s logy (pozadi + nadpis), pruh + panel + text + zvyrazneni newsletteru |
| Stavove barvy | kladny stav (skladem, potvrzeno), upozorneni (posledni kusy), chyba (neni skladem, storno) — odstiny pro hover a text se dopocitaji |
| Formularova pole | pozadi, ramecek, text i placeholder VSECH poli na webu (vyhledavani, filtry, pokladna, rezervace, ucet) se ridi paletou — neni potreba je stylovat rucne |
| Typografie | systemovy rez pisma, **vlastni pismo z pevneho seznamu (12 pisem, servirovana z vlastniho serveru) zvlast pro text a pro nadpisy**, velikost / tucnost / prostrkani nadpisu |
| Nadpisy a popisky sekci | (zalozka Pismo, od 2026-11-10) **velikost, zarovnani a barva nadpisu sekci hlavni stranky** (kategorie, clanky, loga, socialni site) **a nadpisu bloku stranky** (vyzva k akci, cenik, odpocet, tlacitko do funnelu, pokladna, vyhody, reference, caste otazky; vychozi = jako nadpis hlavniho slideru), velikost a barva **uvodniho textu** pod nadpisem, **stitek nad nadpisem** ve slideru (obrys / plny / jen text + barva), velikost a barva **popisku karet** (clanky, kategorie, prispevky). Vsech sest zakladnich presetu ma tyto volby stejne (vychozi), barvy se odvodi z palety. |
| Tvary | zaobleni tlacitek a karet, styl stinu, velka/mala pismena v tlacitkach |
| Rozlozeni | sirka textoveho obsahu, mezery mezi sekcemi, rozlozeni hlavicky a paticky, styl menu, slider, vypis clanku, karta clanku, newsletter |
| Rozlozeni | **Kategorie na hlavni strance** — osm podob: Dlazdice, Karty, Vodorovne posouvani, Motion carousel, Motion dlazdice, Reflektor, Coverflow, Mozaika. Nese ji preset, ale sekce si ji muze pretlacit sama (viz nize) |
| Pozadi | obrazek na pozadi vcetne prizpusobeni, chovani pri scrollu a tmaveho prekryvu |
| Animace | intenzita postupneho zobrazovani obsahu pri scrollovani a spolecne casovani: **zpozdeni** (zadne / kratke / stredni / dlouhe), **prubeh** (plynuly / zpomaleny dojezd / s presahem / rovnomerny) a **rozestup** postupne se objevujicich polozek (tesny / stredni / volny) |

**Druh animace pri doscrollovani** (bez animace, prolnuti, zdola, zleva, zprava,
priblizeni, poloviny ze stran, polozky postupne) se voli u kazdeho bloku stranky
(pole "Animace") a u kazde sekce hlavni stranky v jejim editoru; Design webu ani
preset ho nenese. "Poloviny ze stran" maji jen sloupce (presne dva) a uvod
s obrazkem vedle textu, "polozky postupne" mrizky karet a seznamy.

### Umi, ale NE tady — na vlastni strance sekce

Nektera nastaveni vzhledu **nejsou** v "Design webu", protoze patri
k obsahu konkretni sekce, a **preset je proto nenese**. Kdyz predloha zada
neco z tohohle seznamu, posli uzivatele na prislusnou stranku, misto abys to
resil vlastnim CSS:

- **Hlavni stranka → Kategorie na hlavni strance**: podoba sekce (*Zobrazit na
  strance jako* — pretlaci volbu z presetu; hodnota "Prevzit z nastaveni
  vzhledu" ji vraci presetu), sirka bloku v pixelech, zarovnani bloku,
  vodorovne zarovnani obsahu, pocet dlazdic v rade, mezera mezi nimi, pomer
  stran obrazku, efekt pri najeti mysi (vcetne *Svetelneho paprsku* — odlesk
  sledujici kurzor a prostorovy naklon karty), nastaveni nadpisu sekce
  (zarovnani, velikost, tucnost, velikost znaku, prostrkani, mezera pod nim —
  plati jen se zapnutym *Vlastni vzhled nadpisu*; vypnuty = nadpis jako
  ostatni sekce podle "Nadpisy a popisky sekci")
  a u pohyblivych podob rychlost, smer, prodleva, pozastaveni pri najeti,
  sipky a tecky. **Barvy** teto sekce ale zustavaji v "Barvy sekci" — jen
  odtud je nese preset.
- **Hlavni stranka → Slidery a bannery** (od 2026-10-13 jich muze byt vic):
  kazdy slider si muze pretlacit podobu z presetu (*Podoba* — "Podle vzhledu
  webu" ji vraci volbe *Rozlozeni → Hlavni slider*), ma vlastni vysku (vcetne
  "podle obsahu" pro tenky CTA pruh), zarizeni a umisteni. U snimku: rozlozeni
  obrazku (text pres obrazek / obrazek vlevo ci vpravo / bez obrazku), orez a
  vyrez obrazku, ztmaveni, podklad textu (karta, sklo), barva plochy (panel,
  pozadi webu, hlavni barva), sirka textu, styl tlacitka a druhe tlacitko.
  Kdyz predloha chce CTA blok "obrazek vedle textu" nebo "vyzva na barevnem
  pruhu", nastav to tady, ne vlastnim CSS.
- **Hlavni stranka → Logo carousel**: obsah pasu, rychlost a zpusob posouvani.
- **Web → Top banner**: vlastni barvy banneru.
- **Obchod → Nastaveni → Design webu nastaveni** (jina stranka nez ta,
  o ktere je tenhle navod — patri e-shopu): rozlozeni katalogu, tlacitko
  "Do kosiku" a podoba **priznakovych sekci** (osm podob vcetne plynuleho
  posunu a Coverflow, sirka bloku, zarovnani, pocet karet v rade, pomer
  stran, nadpis sekce, efekt pri najeti mysi a chovani pohybu). Preset
  vzhledu **nic z toho nenese** — Super-shop vlastni presety nema.

### Neumi — tohle je duvod pro vlastni CSS

Sklo a rozostreni, vlasove ramecky a rohove znacky, mono mikropopisky se
sirokym prostrkanim, gradientni text, prekryvy pres obrazky, mrizky a zrno,
filtry obrazku (`grayscale`), tvary specificke pro jednu sekci.

(Nadzvednuti pri najeti mysi uz do teto skupiny **nepatri** u sekce
kategorii — ma tam vlastni volbu, viz vys.)

### Neumi vubec — rekni to nahlas

**Zmenu kompozice a poradi sekci.** Ta je dana sablonou webu. Z predlohy
prenasis *vizualni jazyk*, ne rozlozeni jeji konkretni stranky. Kdyz predloha
stoji na jedinecnem rozvrzeni (dvousloupcovy shell, prihlasovaci obrazovka),
rekni uzivateli, ze prenesitelna je paleta, typografie a hustota — ne layout.

---

## 3. Poradi vyplnovani

1. **Svetly / tmavy rezim** — vzdy prvni. Prepina odvozene odstiny; kdyz ho
   nastavis az po barvach, posuzujes mezitim kontrasty proti spatnym hodnotam.
2. **Barvy**
3. **Barvy sekci** (hlavicka, paticka, kategorie, pas s logy, newsletter)
4. **Typografie** (a hned pod ni **Nadpisy a popisky sekci**) vcetne vlastniho pisma z pevneho seznamu (Inter, Roboto, Open Sans, Montserrat, Nunito, Outfit, Source Sans 3, Work Sans, IBM Plex Sans, Playfair Display, Merriweather, IBM Plex Mono; jine pismo pole odmitne)
5. **Tvary a rozlozeni**
6. **Vlastni CSS / JS**
7. **Top banner** — ma vlastni barvy na sve strance (Web → Top banner).
   Po zmene palety ho zkontroluj, jinak zustane z predchoziho vzhledu.

Pod kazdym barevnym polem je **spocitany kontrast** vuci protejsku. Cervene
"necitelne" znamena, ze text v te kombinaci navstevnik neprecte — vyres to
jinou barvou nebo cilenym pravidlem v CSS, nikdy to nenechavej byt.

---

## 4. Vlastni CSS — pravidla

**Zadny `@import` z Google Fonts.** Pismo vybirej v poli Pismo pro text / nadpisy
(12 pisem z vlastni domeny). Kdyz `@import` ve vlastnim CSS presto je, platforma ho
pri vykresleni odstrani a znama pisma prevede na lokalni (`localizeGoogleFonts`),
ostatni zahodi. `customJs`, ktery by font pridal dynamicky, to nepokryje.

**Piš proti skutecnym tridam webu.** Nejcasteji potrebne:

```
.header, .main-menu
.submenu-card, .submenu-mega, .submenu-mega-inner, .submenu-mega-columns, .submenu-mega-column,
.submenu-mega-heading, .submenu-mega-link, .submenu-mega-title, .submenu-mega-description,
.submenu-mega-thumb, .submenu-mega-promos, .submenu-mega-promo, .submenu-mega-promo-title,
.submenu-mega-promo-image (karta s podpolozkami v menu; .submenu-card = mala karta i seznam
                          na telefonu, .submenu-mega = siroka, jen od 1024 px. Sirka a animace se voli ve Web →
                          Vzhled → Menu → Zobrazeni na webu, ne v CSS; na <nav class="main-menu">
                          pak jsou tridy menu--submenu-card|container|full, menu--anim-*,
                          menu--speed-*, menu--ease-*, menu--stagger, menu--backdrop, menu--mega (siroka
                          karta), menu--animated. Polozka s podpolozkami muze byt <button class="menu-item">
                          misto <a> (volba „jen tlacitko“) – cilte .main-menu .menu-item, ne .main-menu a.
                          Promenne: --submenu-duration, --submenu-easing, --submenu-max-width;
                          --submenu-inset = okraj obsahu hlavicky, meri ho web sam)
.language-switcher, .language-switcher--header, .language-switcher--menu,
.language-switcher__link, .language-switcher__flag,
.language-switcher--dropdown, .language-switcher--flags, .language-switcher__toggle, .language-switcher__menu,
.language-switcher__chevron (prepinac jazyku, jen pri 2+ jazycich webu; odkazy jen
                          na ostatni jazyky; desktop v .header-tools, pod 1024 px
                          v rozbalovacim menu; barva = currentColor. Rozsiruje
                          .header-tools ~64 px – rezervu pro ikony nedavat napevno;
                          __flag = SVG vlajka 1.5em x 1em u stylu Vlajka /
                          Vlajka a zkratka v Jazyky webu, cestina ma znacku CZ; pri 3+
                          jazycich v hlavicce --dropdown: __toggle = tlacitko s
                          aktualnim jazykem, __menu = rozbaleny seznam s pozadim
                          --header-bg)
.btn, .btn--primary, .btn--secondary, .btn--default
.main-slider, .main-slider__title, .main-slider__overlay, .main-slider__chevron
.main-slider__content, .main-slider__eyebrow, .main-slider__actions
.main-slider__button, .main-slider__button--primary / --outline / --secondary
.main-slider--fluid, .main-slider--height-<vyska>, .main-slider--devices-<zarizeni>
.main-slider__slide[data-image-layout="left|right|none|background"]
.main-slider__slide[data-panel="box|glass"]  [data-color="surface|base|primary"]
.section-title, .section-intro   (nadpis a uvod sekce hlavni stranky; tez
                                 .home-categories__title, .actual-articles__title,
                                 .logos-carousel__title, .social-feed__intro, .block-faq__title)
.main-slider__pause      (kulate tlacitko Pozastavit ve sloupci sipek; slider ma [data-pause="true"])
.main-slider__slide[data-motion="zoomIn|zoomOut|pulse"]  [data-motion-origin]  [data-motion-strength]
                         (animace obrazku; --slide-motion-duration, --slide-motion-scale)
                         (slider / CTA banner; data-atributy nesou volby snimku)
.home-categories, .home-categories__title, .home-categories__card
.home-categories__item, .home-categories__overlay, .home-categories__grid
.home-categories__arrow, .home-categories__chevron, .home-categories__dot
.product-flag-carousel, .product-flag-carousel__title, .product-flag-carousel__card
.product-flag-carousel__nav, .product-flag-carousel__chevron
.product-card, .product-card__media, .product-flag-carousel__card
.article-container article, .image
.newsletter--premium, .newsletter__badge, .newsletter__heading, .newsletter__subtitle
.footer-newsletter, .site-footer, .footer-bottom
.footer-legal, .footer-legal__withdraw, .footer-legal__toggle, .footer-legal__list   (pravni odkazy spodni listy)
.social-links, .social-links__link                 (ikony siti v paticce)
.social-feed, .social-feed--grid, .social-feed--row, .social-feed--badge   (panel prispevku ze socialni site / Google recenzi)
.social-feed__header, .social-feed__intro, .social-feed__list, .social-feed__item
.social-feed__link, .social-feed__media, .social-feed__badge, .social-feed__title
.social-feed__text, .social-feed__meta, .social-feed__follow
.social-feed__summary, .social-feed__score, .social-feed__stars, .social-feed__count   (Google recenze: celkove hodnoceni)
.social-feed__author, .social-feed__avatar   (Google recenze: autor na karte, data-kind="review")
  atributy: data-platform (koren), data-aspect="square|portrait|landscape" a data-kind (na __item)
# Sekce prodejni stranky (hero, vyhody, cenik, FAQ, reference, odpocet, karta produktu, tlacitko do funnelu)
.block-hero, .block-hero--right, .block-hero--left, .block-hero--background
.block-hero--center, .block-hero__bg, .block-hero__content, .block-hero__eyebrow
.block-hero__title, .block-hero__text, .block-hero__actions, .block-hero__primary
.block-hero__secondary, .block-hero__media, .block-hero__image
.block-benefits, .block-benefits__title, .block-benefits__text, .block-benefits__list
.block-benefits__list--two, .block-benefits__list--three, .block-benefits__list--four, .block-benefits__item
.block-benefits__icon, .block-benefits__item-title, .block-benefits__item-text
.block-pricing, .block-pricing__title, .block-pricing__text, .block-pricing__plans
.block-pricing__plan, .block-pricing__plan--highlighted, .block-pricing__badge, .block-pricing__name
.block-pricing__price, .block-pricing__amount, .block-pricing__period, .block-pricing__features
.block-pricing__button
.block-faq, .block-faq__title, .block-faq__list, .block-faq__item
.block-faq__question, .block-faq__answer
.block-testimonials, .block-testimonials__title, .block-testimonials__list, .block-testimonials__item
.block-testimonials__rating, .block-testimonials__rating-text, .block-testimonials__quote, .block-testimonials__author
.block-testimonials__avatar, .block-testimonials__person, .block-testimonials__role
.block-countdown, .block-countdown__title, .block-countdown__text, .block-countdown__timer
.block-countdown__unit, .block-countdown__value, .block-countdown__label, .block-countdown__expired
.block-countdown__end, .block-countdown__button
.block-product-card, .block-product-card__media, .block-product-card__image, .block-product-card__body
.block-product-card__name, .block-product-card__description, .block-product-card__price, .block-product-card__price-line
.block-product-card__compare, .block-product-card__button
.block-funnel-cta, .block-funnel-cta__title, .block-funnel-cta__text, .block-funnel-cta__button
.page-block-gallery__grid, .page-block-gallery--grid|--masonry|--slider, .page-block-gallery--cols-2 az --cols-6 (promenne --gallery-cols, --gallery-gap)
.page-block-gallery__card, .page-block-gallery__more, .page-block-gallery__arrows, .page-block-gallery__arrow, .page-block-gallery__pager  (blok Galerie)
.lightbox, .lightbox__content, .lightbox__image, .lightbox__close, .lightbox__nav, .lightbox__nav--prev, .lightbox__nav--next, .lightbox__info, .lightbox__counter, .lightbox__caption, .lightbox__hint  (zvetsena fotka, i u galerie produktu a sluzby)
.block-checkout, .block-checkout__heading, .block-checkout__text, .block-checkout__product
.block-checkout__image, .block-checkout__name, .block-checkout__price, .block-checkout__note  (formular ma tridy pokladny e-shopu)
.block-webinar, .block-webinar__heading, .block-webinar__text, .block-webinar__when, .block-webinar__description
.block-webinar__form, .block-webinar__field, .block-webinar__consent, .block-webinar__button, .block-webinar__message
.form-block, .form-block__heading, .form-block__text, .form-block__status, .form-block__success, .form-block__form
.form-block__summary, .form-block__required-hint, .form-block__field, .form-block__label, .form-block__required, .form-block__input
.form-block__choices, .form-block__choices--invalid, .form-block__choice, .form-block__consent, .form-block__link, .form-block__help
.form-block__error, .form-block__button, .form-block__captcha, .form-block__captcha-notice, .form-block__captcha-link  (blok Formular – vlastni formulare; zaskrtavatka a prepinace kresli sdilene pravidlo webu)
.members-locked, .members-locked__actions, .members-locked__button, .members-locked__button--primary  (zamcena stranka: vyzva k prihlaseni / koupi)
.site-modal, .site-modal__dialog, .site-modal__heading
.site-modal__body, .site-modal__actions, .site-modal__close  (vyskakovaci okno)
.restaurant-menu, .restaurant-status, .restaurant-nav, .restaurant-section
.restaurant-dish, .restaurant-dish__body, .restaurant-dish__price, .restaurant-btn
.restaurant-dialog, .restaurant-dialog__group, .restaurant-dialog__option
.restaurant-dialog__total, .restaurant-dialog__add
.restaurant-checkout, .restaurant-field, .restaurant-choice
.restaurant-zone, .restaurant-summary, .restaurant-summary__grand
                         (rezim restaurace v e-shopu: jidelni listek, okno
                          voleb, pokladna, souhrn objednavky)
.favorite-toggle, .favorite-toggle--active, .favorites-count
.product-card__favorite, .favorites-strip, .favorites-list, .saved-order
                         (oblibene v e-shopu: srdicko u produktu/jidla,
                          pocet v hlavicce, pruh v kosiku, seznam a ulozene
                          objednavky v zakaznickem uctu)
.inquiry-actions, .inquiry-actions--after-cart, .inquiry-button
.inquiry-add, .inquiry-count, .icon-btn--inquiry
.inquiry-dialog, .inquiry-dialog__head, .inquiry-dialog__close
.inquiry-dialog__action, .inquiry-dialog__done, .inquiry-dialog__skeleton
.inquiry-items, .inquiry-items__row, .inquiry-items__image
.inquiry-items__name, .inquiry-items__qty, .inquiry-items__remove
.inquiry-form, .inquiry-form__field, .inquiry-form__consent
.inquiry-form__error, .inquiry-form__note, .inquiry-form__policy
.inquiry-form__submit, .inquiry-strip, .inquiry-strip__btn, .inquiry-page
.inquiry-page__thanks
                         (poptavky v e-shopu: tlacitka Poptat a + Do
                          poptavky u produktu, u prodavaneho produktu pod
                          kosikem `--after-cart`; ikona s poctem polozek v
                          hlavicce; okno s formularem, kostrou pri nacitani
                          a polozkami s malym obrazkem; pruh v kosiku;
                          samostatna stranka bez JavaScriptu s podekovanim)
.rating-stars, .rating-stars--compact, .rating-stars__star, .rating-stars__text
.restaurant-dish__rating, .reviews-section, .reviews-summary
.reviews-summary__score, .reviews-summary__average, .reviews-summary__distribution
.reviews-summary__label, .reviews-summary__bar, .reviews-summary__fill
.reviews-verification, .reviews-sort, .reviews, .reviews-more, .reviews-empty
.review, .review__head, .review__author, .review__date, .review__verified
.review__text, .review__reply, .review__reply-title, .review__reply-text
.review-page, .review-items, .review-item, .review-item__note
.review-form, .review-form__count, .review-form__check, .review-form__thanks
.rating-input, .rating-input__stars, .rating-input__option
.rating-input__radio, .rating-input__star
.my-reviews, .my-reviews__back, .my-reviews__list, .my-reviews__pages
.review__actions, .review__confirm, .review__confirm-text
                         (hodnoceni produktu v e-shopu: hvezdicky s prumerem
                          na karte a v jidelnim listku (`--compact`), sekce
                          Hodnoceni na detailu se souhrnem, rozlozenim 1-5,
                          textem o overovani, razenim, seznamem a odpovedi
                          prodejce; stranka hodnoceni objednavky s volbou
                          hvezdicek; Moje hodnoceni v zakaznickem uctu
                          s upravou a dvoukrokovym smazanim)
.product-variants, .product-variants__group, .product-variants__legend
.product-variants__options, .product-variants__options--images
.product-variants__option, .product-variants__option--image
.product-variants__option--unavailable, .product-variants__value
.product-variants__thumb, .product-variants__note, .product-variants__status
.product-variants__pick
                         (varianty produktu v e-shopu: na detailu skupina
                          kazde vlastnosti (`fieldset` + `legend`), volby jako
                          tlacitka s textem nebo nahledy fotek (`--images`,
                          `--image`), nedostupna hodnota `--unavailable` s
                          poznamkou, radek stavu vyberu pod cenou; odkaz
                          „Vybrat variantu“ na kartach, v blocich a v
                          oblibenych misto tlacitka do kosiku)
```

**Napojuj se na promenne, ne na natvrdo zapsane hodnoty:**

```
--primary  --secondary  --tertiary  --on-primary
--color-bg-1  --color-bg-0  --color-surface
--color-text  --color-text-light  --border-color
--success / --warning / --danger            (plochy odznaku, vyplne)
--success-text / --danger-text / --warning-accent   (tytez stavy JAKO TEXT
                                             na pozadi stranky)
--gray-100 … --gray-900
--header-bg / --header-text / --header-link
--footer-bg / --footer-text / --footer-link
--footer-bottom-bg / --footer-bottom-text
--categories-bg / --categories-title   (nadpis kategorii bez vlastni barvy = --section-title-color)
--section-title-size / --section-title-align / --section-title-color / --section-title-gap
--section-intro-size / --section-intro-color   (uvodni text pod nadpisem sekce)
--card-text-size / --card-text-color           (popisky karet)
--eyebrow-fg / --eyebrow-bg / --eyebrow-border-width / --eyebrow-radius
--eyebrow-padding / --eyebrow-transform / --eyebrow-letter-spacing / --eyebrow-photo-fg
                                 (stitek nad nadpisem slideru; nastavuje je "Stitek nad nadpisem")
--slider-arrow-size / --slider-arrow-inset   (velikost a odsazeni sipek
                                 hlavniho slideru; odsazeni obsahu snimku
                                 se z nich dopocita samo)
--slider-height                  (vyska slideru; nastavuje ji podoba/vyska)
--slide-bg / --slide-fg          (barva plochy pod textem snimku a textu na ni)
--logos-carousel-bg / --logos-carousel-title   (nadpis bez vlastni barvy = --section-title-color)
--newsletter-bg / --newsletter-panel-bg / --newsletter-text / --newsletter-accent
--font-body  --font-heading  --font-mono
--card-radius  --btn-radius  --shadow-card
--column-width  --link-decoration  (--column-width = max. sirka textu
                                 stranek a clanku, ne celeho obsahu; prebije ji
                                 "Sirka obsahu" nastavena primo u stranky)
--reveal-distance / --reveal-duration / --reveal-scale
--reveal-delay / --reveal-easing / --reveal-stagger
                                 (zpozdeni, prubeh a rozestup animaci; volbu
                                 u bloku nese atribut data-anim="none|fade|up|
                                 left|right|zoom|split|stagger" na obalu bloku
                                 nebo sekce, bez nej plati vychozi; behem
                                 animace se hybe jen opacity / translate / scale)
```

Uplny seznam s popisem je rozbalovaci **primo pod editorem** v zalozce
"Vlastni kod".

**Kde co je:** „Svetly / tmavy rezim" ma vlastni sekci **„Rezim webu"**
jako prvni volba v Zakladu a prvni skupina v Doladit — prepni ho drive, nez zacnes ladit barvy. Galerie presetu je
prvni zalozka **Sablony**; po kliknuti na „Pouzit" se zmena hned ukaze v nahledu vedle (je to navrh; na web jde az tlacitkem Zverejnit). Presety maji i vlastni polozku **Presety vzhledu** v menu Web → Vzhled (seznam, prejmenovani, razeni, mazani vlastnich) a tlacitko **Pouzit v Designu**, ktere otevre Design webu s vyplnenym presetem.

**Kontrola, ze preset opravdu sedi:** karta v galerii, ktera odpovida
soucasnym hodnotam, ma odznak **Aktivni**; nad galerii je radek s jejim
nazvem. Odvozuje se porovnanim hodnot, takze po jakekoliv rucni uprave
odznak zmizi. Po prenosu presetu do jineho projektu si tim overis, ze se
prenesl cely — kdyz odznak nenaskoci ani hned po "Pouzit", nesedi nektera
hodnota (nejcasteji vlastni CSS/JS orezane pri exportu).

Dalsi pravidla:

- **Tridy `restaurant-*` jsou ve stylech komponent**, ne ve sdilenem CSS, takze
  pravidlo ve Vlastnim CSS casto potrebuje `!important` (jako u promenne).
  Existuji jen kdyz je obchod v rezimu restaurace; nazvy se nemeni.
- **Tridy oblibenych (`favorite-toggle*`, `favorites-*`, `saved-order`)
  existuji jen kdyz je v Nastaveni obchodu zapnute „Oblibene pro prihlasene
  zakazniky“** (srdicko se ukaze i neprihlasenemu, pocet v hlavicce a seznam
  jen prihlasenemu). Jsou take ve stylech komponent, takze pravidlo ve
  Vlastnim CSS casto potrebuje `!important`. Aktivni srdicko ma
  `.favorite-toggle--active` a `aria-pressed="true"`; barvu dej pres
  `color`/`fill`, ne pres `--primary` (na nekterych presetech splyne s
  pozadim).
- **Tridy poptavek (`inquiry-*`) existuji jen kdyz je v Nastaveni obchodu
  zapnute „Zapnout poptavky“** (tlacitka se ukazuji u prezentacnich
  produktu, u prodavanych jen s volbou „Poptavky i u prodavanych produktu“;
  pruh v kosiku jen pri neprazdnem seznamu). Vyjimka: ikona s poctem v
  hlavicce (`.icon-btn--inquiry`, `.inquiry-count`) se ukaze vzdy, kdyz je v
  prohlizeci ulozeny neprazdny seznam poptavky. Jsou ve
  stylech komponent, takze pravidlo ve Vlastnim CSS casto potrebuje
  `!important`. Okno je nativni `<dialog>` (`.inquiry-dialog`), jeho pozadi je
  `::backdrop`. Barvu a ramecky tlacitek dej pres `currentColor`/`border`, ne
  pres `--primary` (na nekterych presetech splyne s pozadim); skryta
  past proti botum `.hp-trap` se nesmi zobrazit ani stylovat.
- **Tridy hodnoceni (`rating-*`, `reviews*`, `review*`, `my-reviews*`) existuji
  jen kdyz je v Nastaveni obchodu zapnute „Zapnout hodnoceni“**; hvezdicky na
  karte a sekce se souhrnem a seznamem jen u produktu s aspon jednim
  zobrazenym hodnocenim (jinak sekce ukaze jen text o overovani a
  `.reviews-empty`). Jsou ve stylech komponent, takze pravidlo ve Vlastnim CSS
  casto potrebuje `!important`. Hvezdicky maji barvu `currentColor` — barvu dej
  pres `color` na `.rating-stars`/`.rating-input`, nikdy pres `--primary` (na
  nekterych presetech splyne s pozadim). Text o overovani
  (`.reviews-verification`) a stitek „Overeny nakup“ (`.review__verified`)
  nikdy neskryvej — vyzaduje je zakon. Fokus hvezdicky
  (`.rating-input__radio:focus-visible + .rating-input__star`) musi zustat
  viditelny.
- **Nahled barvy ma pod fotkou text hodnoty** (`.product-variants__option--image
  .product-variants__value`). Je to nazev volby pro ctecky i pro oko — neskryvej
  ho (`display: none` by volbe vzal nazev).
- **Tridy variant (`product-variants*`) existuji jen u produktu, ktery ma v
  administraci varianty** (velikost, barva). Jsou ve stylech komponent, takze
  pravidlo ve Vlastnim CSS casto potrebuje `!important`. Volba je nativni
  prepinac (`input type=radio`) skryty uvnitr `label.product-variants__option`
  — vybrana volba je `.product-variants__option:has(input:checked)`, fokus
  `:has(input:focus-visible)`; fokus nikdy neskryvej a volbu nezmensuj pod
  44 × 44 px. Nedostupnou hodnotu (`--unavailable`) nerozlisuj jen barvou, text
  „(nedostupne)“ (`.product-variants__note`) nech videt. Radek
  `.product-variants__status` je hlaseni pro ctecku — neskryvej ho.
- **Prebiti promenne potrebuje `!important`** — nastaveni z administrace se
  vklada take s nim.
- **`::before`/`::after` na polozce menu je FLEX POLOZKA, ne inline znacka.**
  `.menu-item` je `display: flex` s vlastnim `gap`, takze:
  `display: inline-block` se blokifikuje, `vertical-align` nic nedela a
  vlastni `margin-right` se **pricte** k `gap` — ozdoba se pak od popisku
  odtrhne a vypada jako samostatny prvek mezi polozkami. Pouzij
  `flex: 0 0 auto` a mezeru nech na `gap`u.
- **Male kolecko delej vyplni, ne obrysem.** Pri 4-5 px je 1px obrys skoro
  cely ram, takze se kolecko vykresli hranate. `background` + `border-radius: 50%`.
- **Aktivni polozka menu se pozna pres `li[aria-current='page']`**, ne pres
  `.is-active` — ta trida v teto sablone neexistuje a pravidlo by tise
  nikdy nenaskocilo.
- **`.menu-item::after` uz je obsazene** variantou menu „podtrzeni". Jeden
  prvek ma jen jedno `::after`, takze druhe pravidlo se s nim SLIJE (ne
  prepise): vysledek zdedi vypln a pozicovani z jednoho a okraje s rotaci
  z druheho. Kdyz na polozku menu potrebujes dalsi ozdobu, dej ji vlastni
  prvek nebo `::before`, nikdy druhe `::after`.
- Do CSS nedavej to, co uz nastavil token (pismo, radius, stin, sedou skalu).
  Kdyz to tam nechas, priste nikdo nepozna, co vzhled ridi.
- Piš do CSS komentar, **co uz resi nastaveni** — usetri to priste hledani.
- Barva textu na barevnych plochach je token `--on-primary`; kdyz das na
  tlacitko svetlou vypln, uprav ji, at popisek zustane citelny. Prazdne pole
  "Barva textu na barevnych plochach" ji dopocita ze svetlosti hlavni barvy,
  takze vyplnuj jen kvuli prebiti automatiky.
- Stavovou barvu **jako text** ber pres `--success-text` / `--danger-text` /
  `--warning-accent`, ne pres `--success` / `--danger`. Ty prvni se michaji
  k barve textu stranky, takze drzi citelnost i na tmave a barevne palete;
  syta varianta patri na plochu odznaku, kde text nese `--on-danger`.
- **Sytá barva pozadi ma strop kontrastu.** Na `--color-bg-1` jako `#DF5533`
  dosahne i cistě bily text jen 3,83:1 — 4,5:1 tam nejde vyladit zadnou
  barvou textu. Kdyz kontrola kontrastu hlasi nizke cislo u vsech textu
  naraz, je na vine pozadi, ne jednotlive pole.

---

**Zaskrtavatka a prepinace:** kresli je jedno pravidlo platformy (ramecek
`currentColor`, vypln `--primary`, znacka `--on-primary`). `accent-color` na ne
nema vliv. Barvu zmen pres `--primary`; jiny tvar pres selektor s tridou, napr.
`.consents input[type='checkbox']` — samotne `input[type='checkbox']` nestaci.

## 5. Vlastni JS — jen kdyz to CSS neumi

Vetsina "efektu" z predloh je CSS. JS pouzij jen na to, co CSS opravdu neumi
(vrstva na platne, mereni, reakce na skutecny obsah). Pak plati:

- vse dekorativni ma `pointer-events: none` a chova se **fail-open** — kdyz
  skript spadne, stranka funguje dal,
- respektuj `prefers-reduced-motion`,
- pauzuj animace pri `document.hidden`,
- **na odkryvani obsahu nepouzivej IntersectionObserver.** V praxi se stalo,
  ze pozorovatel neodpalil a nadpisy zustaly trvale neviditelne. Deterministicky
  sweep pres `getBoundingClientRect` navazany na `scroll`/`resize` je o par
  radku delsi, ale nema stav, ve kterem obsah zmizi.
- Web meni obsah bez znovunacteni stranky → nove prvky dosleduj
  `MutationObserver`em.
- Pri zmene vzhledu **stary JS smaz**, kdyz uz k nove predloze nepatri.
- **Merici a reklamni kody** (Tag Manager, Meta Pixel, Hotjar, Clarity) do
  vlastniho JS nepatri — ten se spousti hned, bez souhlasu navstevnika. Patri
  do pole "Merici kody (spusti se az po souhlasu)" vedle nej; to se neprenasi
  s presetem a web ho spusti az po souhlasu s analytikou.

---

## Pristupnost vlastniho CSS/JS

Vlastni CSS/JS zije mimo tento repozitar, takze ho nevidi Svelte kompilator
ani `a11y-reviewer` — pristupnost noveho interaktivniho prvku (vlastni
karusel, rozbalovaci panel, popup, zalozky) je tu **na tobe**. U e-shopu
a rezervaci to navic neni jen dobra praxe: EU/CZ zakon (European
Accessibility Act, ucinny od 28. 6. 2025 pro soukrome e-shopy a rezervacni
sluzby online) vyzaduje WCAG 2.1 AA na checkoutu, prihlaseni a vyberu
terminu — podrobne `skills/accessibility-and-aria/SKILL.md`, sekce "Pravni
zaklad".

- **Interaktivni prvek = spravna role.** Klikaci `<div>` je pro odecitac
  bezejmenny blok — pouzij `<button>`/`<a>`, nebo dej `<div>`u `role=` +
  `aria-label`.
- **Co reaguje na mys, musi reagovat i na klavesnici.** Ke kazdemu
  `mouseenter`/`mouseleave` pridej `focusin`/`focusout` — jinak kdo
  prochazi obsah Tabem, dostane pod ruce chovani, ktere nejde ovladat ani
  videt konec.
- **Ikonove tlacitko potrebuje `aria-label`**, ktery popisuje aktualni stav
  (ne DOM): `otevrit-menu` → `zavrit-menu` po kliknuti, ne staticky text.
- **Viditelny fokus.** `outline: 2px solid currentColor` na kazdem novem
  ovladacim prvku — nikdy zadny `--primary`, ktery muze na nektere palete
  splynout s pozadim (viz bod nize o kontrastu).
- **Dotykovy cil 44×44 px s odstupem od sousedu** — min. ~16 px, vic u
  cilu, ktere jde snadno zamenit.
- **Kontrast pres `currentColor`, ne pevnou/`--primary` barvu**, kdyz prvek
  zije v hlavicce/paticce — hlavni barva se muze trefit do barvy pozadi
  a zmizet na nektere palete. Meritka: 4,5:1 bezny text, 3:1 velky text
  a netextove prvky.
- **`prefers-reduced-motion`** — kazda animace jen v koncovych stavech, bez
  prechodu.
- Kdyz novy JS otevira/zaviri modalni okno, zamkni fokus dovnitr a Escape
  ho zavre a vrati fokus na spoustec — presne jako u vestaveneho
  vyskakovaciho okna.

Rychla kontrola primo na webu: nacti stranku, **odpoj mys** a projdi novy
prvek jen klavesnici (Tab, Enter/Space, Escape). Kdyz neco nejde ovladat
nebo neni videt, kde je fokus, je to nalez — oprav pred publikovanim, ne az
kdyz na to nekdo narazi.

---

## 6. Overeni — vzdy na skutecnem webu

Nahled v administraci je od 2026-12-03 skutecny web s navrhem vzhledu. Klik na
cast webu (hlavicka, tlacitko, text, sekce, paticka, pozadi) otevre vlevo jen
jeji nastaveni (u sekce hlavni stranky i tlacitko „Upravit obsah sekce", ktere
vede do editoru jejiho obsahu); s vypnutym „Vybirat casti" se da web proklikat. Jde prepnout
na sirku mobilu a tabletu ( bez nastavene adresy nahledu
zustava zjednodusena ukazka). Ukazuje barvy, pismo i vlastni CSS, ale **vlastni
JS, mereni, vyskakovaci okna a cookie lista v nem zamerne nebezi**. Po
zverejneni kontroluj na webu, ne jen v nahledu.

Rychla kontrola v konzoli prohlizece na webu:

```js
const cs = getComputedStyle(document.documentElement);
({
  pismo:      cs.getPropertyValue('--font-body').trim(),
  nadpisy:    cs.getPropertyValue('--font-heading').trim(),
  sedaSkala:  cs.getPropertyValue('--gray-100').trim(),
  textNaBarve:cs.getPropertyValue('--on-primary').trim(),
  radius:     cs.getPropertyValue('--card-radius').trim(),
})
```

Projdi aspon: hlavni stranku, vypis clanku, detail clanku, obchod (katalog
i detail produktu), rezervace, jeden formular a **mobilni sirku (375 px)**.
E-shop je nejcastejsi misto, kde svetla sablona "prosviti" tmavou paletou.

---

## 7. Ulozit jako preset (a pripadne vyvezt)

Hotovy vzhled uloz jako **vlastni preset** pojmenovany podle predlohy. Nese
i vlastni CSS/JS, takze je to kompletni snapshot.

Ma-li putovat na jiny web na teto platforme: **Exportovat** (ikona na karte
presetu) vytvori JSON soubor, ktery se jinde nahraje pres **Importovat**.
Presety se pri importu jen pridavaji, nic neprepisuji.

Soucasti presetu **nejsou** obrazky na pozadi (media se mezi weby neprenaseji)
a texty newsletteru.

**Stavba uvodni stranky (od 2026-12-05):** pri ulozeni presetu lze zaskrtnout
**Prilozit stavbu uvodni stranky**. Preset si zapamatuje typy, poradi,
rozlozeni a pocet polozek bloku zverejnenych stranek na hlavni strance - zadne
texty, odkazy, obrazky ani vybrane zaznamy. Po pouziti presetu nabidne
administrace **Zalozit z nich stranku**; do existujici stranky se sekce vlozi
tlacitkem **Vlozit sekce z presetu**. Nic se neulozi bez ulozeni stranky.
V nahledu stoji na miste chybejiciho obrazku ramecek
`.block-image-placeholder` s doporucenymi rozmery; zverejneny web ho nema.
Ktere bloky preset nese, ukaze rozbalovaci radek **Bloky ve stavbe stranky** na
karte presetu, v detailu presetu i v okne importu.

Od 2026-12-06 stavba nese i zapnute sekce hlavni stranky: **Slidery a bannery**,
**Kategorie na hlavni strance**, **Aktualni clanky** a **Logo carousel**
(rozlozeni, poradi, pocet polozek; obchod a socialni site ne). Po pouziti presetu
je nastavi tlacitko **Nastavit sekce uvodu podle presetu** - po potvrzeni se
zapisi hned. Existujici slidy, kategorie a loga se nemeni; prazdna sekce dostane
vychozi polozky bez obrazku. Sekce se radi nad nebo pod stranku zalozenou
z presetu, presne prokladani mezi vice strankami se neprenasi.

> Preset ze souboru muze nest cizi CSS/JS, ktery se po pouziti spusti na webu.
> Importuj jen soubory z duveryhodneho zdroje — administrace na to pri importu
> upozorni.

---

## 8. Kdyz administraci obsluhujes automatizovane

Tahle cast plati jen pro agenta, ktery klika v prohlizeci misto cloveka.
Ctyri veci, ktere jinak stoji cas:

- **Vyberova pole** (Radix) nereaguji na programovy `click()` na polozku.
  Otevri seznam skutecnym kliknutim; rozbaleny seznam se vykresluje mimo
  hlavni strom a **na screenshotu neni videt**, ale v pristupnostnim stromu
  stranky ano — polozky ber odtud.
- **Textova pole** (vcetne barevnych) jdou nastavit programove pres nativni
  setter hodnoty + udalosti `input` a `change`.
- **Editor kodu virtualizuje radky** — v dokumentu je jen viditelna cast.
  Vyber pres DOM proto nestaci; pouzij skutecne `Ctrl/Cmd+A` a vlozeni pres
  `paste` udalost. Po vlozeni zkontroluj **pocitadlo pod editorem**
  ("X radku · Y kB") — odhali, ze se vlozila jen cast.
- **Snimek zalozky na pozadi** muze prijit prazdny. Nez uzavres, ze je stranka
  rozbita, prepni na ni a zopakuj.

---

## 9. Kontrolni seznam pred predanim

- [ ] Zaloha predchoziho vzhledu je ulozena jako preset
- [ ] Rezim (svetly/tmavy) odpovida HTML predloze, ne jen jeji hlavicce
- [ ] Zadna kontrastni hlaska nesviti cervene
- [ ] Top banner ladi s novou paletou
- [ ] Nadpisy sekci hlavni stranky (velikost, zarovnani, barva) odpovidaji predloze — nastavene v "Nadpisy a popisky sekci", ne vlastnim CSS
- [ ] Vlastni CSS neobsahuje to, co uz umi nastaveni
- [ ] Stary vlastni JS je smazany, kdyz uz k vzhledu nepatri
- [ ] Novy interaktivni prvek z vlastniho CSS/JS jde ovladat jen klavesnici
      a ma viditelny fokus (viz "Pristupnost vlastniho CSS/JS")
- [ ] Overeno na webu (ne jen v nahledu) vcetne e-shopu a mobilu
- [ ] Vzhled ulozen jako pojmenovany preset
- [ ] Uzivateli receno, co z predlohy prenest neslo a proc

---

## 10. Co nedelat

- Nesahej na kod webu — na tohle je nastaveni v administraci.
- Nepridavej pismo pres `@import`, kdyz na nej existuje pole **Pismo pro text / pro nadpisy**. Pismo mimo seznam ani `@import` z Googlu nepouzivej — posila IP navstevnika do USA (GDPR); navrhni nejblizsi pismo ze seznamu.
  (Neproporcionalni pismo pro mikropopisky sve pole nema — to `@import` ma.)
- Neprepisuj cizi ulozeny preset bez zeptani; zaloz novy.
- Nemaz obsah (stranky, bloky, kategorie) kvuli vzhledu.
- Neslibuj prenos rozvrzeni stranky — prenasis vizualni jazyk.
- Neuklizej po sobe az nakonec: zkusebni presety a zaznamy smaz hned.

### Orientace v nastavení kategorií a příznakových sekcí

Kategorie mají záložky Obsah a zveřejnění, Zobrazení a rozložení, Nadpis
sekce (text i vzhled) a Pohyb a ovládání. Nejdřív vyber rozložení: podle
něj se ukážou odpovídající volby pohybu. Při převzetí vzhledu webu zůstávají
viditelné všechny volby. Vypnutí automatiky skryje rychlost, prodlevu, směr
a pauzu; ruční ovládání zůstává. Skryté hodnoty se zachovají a Uložit
platí pro všechny záložky. Stejné pravidlo platí pro příznakové sekce e-shopu.

### Nové pohybové varianty

V záložce Pohyb a ovládání nyní vyberete rozložení přímo, bez přepínání jinam. Rychlé volby nastaví pohyb jedním kliknutím a lze je vrátit. Kruhový 3D carousel rozmístí natočené karty po kruhu s aktivní kartou vpředu; 3D otočení karet střídá snímky otočením. Obě varianty mají prodlevu, směr, šipky, tečky a pauzu. Ukázka reaguje ihned, změny webu až po Uložit.

Hodnoty rozložení `flip` a `orbit` lze použít i v presetech vzhledu webu.


### Volitelné CTA vedle kategorií

Kategorie na hlavní stránce → HTML vedle kategorií: zapnout blok, vybrat vlevo/vpravo, vložit HTML nebo ukázkové CTA a upravit odkaz. Uložit. Na mobilu se obsah skládá pod sebe; ověřte obě šířky. Pro vlastní CSS jsou dostupné `.home-categories__side-content` a `.category-cta-button`. Prázdný/vypnutý blok nezabírá sloupec. Jde o obsah kategorií, nikoli globální preset; e-shop se nemění.

---

## 11. Nastaveni projektu pres prohlizec — co kontrolovat proti webu

Tenhle navod slouzi i k prvnimu nastaveni projektu v prohlizeci, ne jen
k prenosu vzhledu. Kazde nastaveni ma na webu konkretni misto, kde se
projevi — po ulozeni ho tam zkontroluj (overeno rucnim testem 2026-10-15).

| Nastaveni v administraci | Kde se projevi na webu | Na co si dat pozor |
| --- | --- | --- |
| Web → Nastaveni → Nazev webu, Popis | `<title>` hlavni stranky = „Nazev – Popis“ | Kdyz je Popis prazdny, web doplni do titulku **nadpis prvniho snimku slideru** na hlavni strance (u snimku se sluzbou s kalendarem nazev te sluzby). Divny titulek v zalozce prohlizece = chybejici Popis, ne chyba slideru. |
| Web → Nastaveni → Socialni site | ikony v dolni liste paticky, ve stejnem poradi | Pole *Vlastni nazev* se stane pristupnym nazvem ikony („FB (otevre se v novem okne)“) — pis cely nazev site, ne zkratku. |
| Web → Vzhled → Menu | odkazy v hlavicce; polozka „Obchod“ bez podpolozek se sama rozbali na vsechny kategorie obchodu | Rozbaleni zahrnuje i zkusebni kategorie — pred predanim smaz nebo nezverejnuj kategorie typu „TEST …“. Polozka s cilem typu stranka vede tam, kam ukazuje vybrana stranka — po prejmenovani stranky zkontroluj, ze „Kontakt“ nevede na jinou stranku. |
| Web → Vzhled → Top banner | pruh uplne nahore, na vsech strankach | Zobrazi se jen se zapnutym prepinacem a uvnitr casoveho okna; navstevnik ho muze zavrit krizkem. |
| Web → Marketing → Vyskakovaci okna | okno podle spousteni (hned / cas / odrolovani / odchod) | Okno „hned“ s frekvenci „pokazde“ vyskoci pri kazdem nacteni — zkusebni okno („Test / Ahoj svete“) vypni, nez web predas. Pro opakovane zobrazeni pouzij zkusebni parametr pod nahledem, ne mazani dat prohlizece. |
| Web → Nastaveni → Presmerovani a Chybejici stranky (404) | stara adresa → nova adresa; seznam adres, na ktere navstevnici narazili na 404 | Pravidlo se hleda **az kdyz by web vratil 404**, nikdy nepreplacne existujici stranku. Cil je jen cesta na tomhle webu (`/nova`), ne cizi web. Pri prechodu ze stareho webu zaloz pravidla predem, zkontroluj `curl -sI https://<web>/stara-adresa` (ocekavej `301` a `location`). Po zmene slugu stranky, clanku, produktu nebo sluzby vznikne pravidlo samo (Vznik: Automaticky) — neprepisuj ho rucne. |
| Web → Hlavni stranka → Slidery | sekce hlavni stranky v poradi podle „Poradi na hlavni strance“ | Nazvy sliderů a snimku („MADDO2“, „Slide 2“) se na webu nezobrazuji, ale nadpis snimku ano. Prazdny nadpis snimku = prazdny kus titulku (viz prvni radek). |
| Obchod → Produkty → Meta titulek | `<title>` detailu produktu a nahled pri sdileni | Vyplneny Meta titulek **nahradi** nazev produktu; prazdny = nazev produktu. |
| Obchod → Nastaveni → Zpusob prodeje „Jen prezentace“ | tlacitko na karte a detailu produktu | Prazdny „Text tlacitka“ znamena **„Mam zajem“** (odkaz na zadanou stranku); se zapnutymi Poptavkami je to tlacitko **„Poptat“** (otevre formular). Oba texty jsou spravne, kazdy pro jinou situaci — nehlas to jako rozpor. |
| Web → Prehled → „Jak to vyjde na webu“ (mapa) | poradi sekci hlavni stranky | Mapa je jediny spolehlivy prehled poradi; cisla v hintech jednotlivych sekci („Obsazeno: 10 slider, 20 kategorie…“) jsou jen vychozi hodnoty sablony, ne skutecny stav projektu. |
| Rezervace → Nastaveni → Verejna URL cesta | prefix adres sluzeb (`/rezervace/kategorie/sluzba`) | Vychozi je `reservation`; po zmene zkontroluj odkaz „Rezervace“ v menu — web ho preklada sam, ale stare sdilene odkazy ne. |
| Rezervace → Pracovni doba | volne terminy v kalendari sluzby | Zdroj bez pracovni doby nema zadne volne terminy. Pole „Den v tydnu“ je v seznamu prelozene na nazev dne; ve formulari se ridte napovedou pod polem (cislovani zacina nedeli). |

Jak overit bez klikani ve webu: na hlavni strance otevri konzoli a vypis
`document.title`, `[...document.querySelectorAll('header nav a')].map(a=>a.textContent+' -> '+a.getAttribute('href'))`
a `[...document.querySelectorAll('footer a[aria-label]')].map(a=>a.getAttribute('aria-label'))`
— titulek, menu a ikony siti musi odpovidat tomu, co jsi prave ulozil.

Co administrace neumi overit za tebe:

- **Nahled v administraci a web nejsou totez.** Nahled nespousti vlastni JS,
  mereni, vyskakovaci okna ani cookie listu.
  Konecna kontrola je vzdy na webu (sekce 6).
- **Mala napoveda u sekce a velka napoveda (`/help/cs.html`) maji stejne
  informace.** Kdyz si odporuji, plati chovani webu — ohlas to jako chybu
  napovedy, nenastavuj podle starsiho textu.
- **Prihlaseni do administrace je na cloveku.** Agent heslo nezadava; kdyz
  je stranka na `/admin/auth/login`, pozadej o prihlaseni v otevrenem okne
  a pokracuj az pote.
