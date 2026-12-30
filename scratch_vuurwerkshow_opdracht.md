# Scratch-opdracht: Maak je eigen vuurwerkshow!

**Leeftijd:** tot en met 12 jaar\
**Niveau:** beginner tot een beetje ervaring\
**Werktijd:** ongeveer 45--60 minuten\
**Programma:** Scratch (scratch.mit.edu)

## De uitdaging

Maak in Scratch een vrolijke vuurwerkshow. Je bouwt je project in **drie
stappen**. Na iedere stap bewaar je je project. In de volgende stap
breid je hetzelfde project uit: je begint dus niet opnieuw.

Je vuurwerk is helemaal digitaal. Je gebruikt gekleurde stippen, sterren
of zelfgemaakte sprites om de lichtshow te maken.

## Wat ga je leren?

-   Een sprite laten bewegen en verdwijnen.
-   Herhalingen gebruiken.
-   Berichten versturen tussen sprites.
-   Zelf een show bedenken met kleuren, geluid en timing.

## Voorbereiding

1.  Open [Scratch](https://scratch.mit.edu/).
2.  Maak een nieuw project.
3.  Kies of teken een donkere achtergrond, bijvoorbeeld een nachtelijke
    lucht.
4.  Verwijder de Scratch-kat als je die niet wilt gebruiken.
5.  Geef je project de naam **Mijn vuurwerkshow**.

------------------------------------------------------------------------

# Stap 1 -- Eén vuurpijl en één knal

**Doel:** laat één vuurwerkster omhooggaan en daarna in een kleur
verschijnen.

### Opdracht

1.  Maak een sprite en noem deze `Vuurwerk`.
2.  Teken een klein stipje of sterretje.
3.  Laat de sprite onderaan het scherm beginnen.
4.  Laat hem omhoog bewegen.
5.  Laat hem op het hoogste punt groter worden of van kleur veranderen.
6.  Laat hem daarna verdwijnen.

### Voorbeeldcode

Zet deze blokken bij de sprite `Vuurwerk`:

``` scratch
wanneer op groene vlag wordt geklikt
ga naar x: (0) y: (-150)
maak grootte (30) %
toon
herhaal (20) keer
    verander y met (8)
    wacht (0.03) seconden
einde
herhaal (8) keer
    verander grootte met (10)
    verander kleur-effect met (15)
    wacht (0.05) seconden
einde
verberg
```

*Tip:* In Scratch vind je de blokken bij **Gebeurtenissen**,
**Beweging**, **Uiterlijken** en **Besturen**. Het blok
`verander kleur-effect met` staat bij Uiterlijken.

### Extra uitdaging

-   Geef de vuurwerkster een andere kleur.
-   Laat hem niet in het midden, maar links of rechts omhooggaan.
-   Voeg een geluid toe op het moment dat hij uit elkaar spat.

### Klaar?

-   [ ] Mijn vuurwerk begint onderaan.
-   [ ] Het beweegt omhoog.
-   [ ] Het verandert bovenin van uiterlijk.
-   [ ] Het verdwijnt weer.

**Bewaar je project.** Je gaat in stap 2 verder met dit project.

------------------------------------------------------------------------

# Stap 2 -- Een echte vuurwerkexplosie

**Doel:** maak van de ene vuurwerkster een explosie met meerdere
gekleurde sterretjes.

### Opdracht

Je breidt je project uit. Maak een tweede sprite: `Sterretje`.

1.  Teken een klein, felgekleurd sterretje.
2.  Laat de sprite eerst verborgen zijn.
3.  Wanneer de vuurpijl bovenaan is, stuur je het bericht `BOEM`.
4.  De sterretjes reageren op dat bericht.
5.  Laat meerdere kopieën in verschillende richtingen bewegen.
6.  Laat ze kleiner worden of verdwijnen.

### Code voor de sprite `Vuurwerk`

Vervang het laatste deel van stap 1 of voeg het bericht toe op het
moment dat de vuurpijl bovenaan is:

``` scratch
wanneer op groene vlag wordt geklikt
ga naar x: (0) y: (-150)
maak grootte (30) %
wis grafische effecten
toon
herhaal (20) keer
    verander y met (8)
    wacht (0.03) seconden
einde
verberg
zend signaal [BOEM v]
```

### Code voor de sprite `Sterretje`

Maak bijvoorbeeld acht kopieën met `maak kloon van mijzelf`. Elke kloon
krijgt een andere richting.

``` scratch
wanneer op groene vlag wordt geklikt
verberg

wanneer ik signaal [BOEM v] ontvang
herhaal (8) keer
    maak kloon van [mijzelf v]
    draai (45) graden
einde

wanneer ik als kloon start
ga naar x: (0) y: (10)
toon
wijs naar richting (willekeurig getal tussen (1) en (360))
herhaal (15) keer
    neem (6) stappen
    verander grootte met (-3)
    wacht (0.04) seconden
einde
verwijder deze kloon
```

**Let op:** Scratch voert de scripts van één sprite naast elkaar uit.
Voor een mooier resultaat kun je de richting van iedere kloon bij het
maken apart instellen. Een eenvoudige manier is om meerdere sterretjes
als losse sprites te maken, elk met een eigen richting.

### Extra uitdaging

-   Gebruik verschillende kleuren.
-   Maak de explosie groter door de sterretjes verder te laten bewegen.
-   Laat sommige sterretjes sneller verdwijnen dan andere.

### Klaar?

-   [ ] De vuurpijl stuurt het bericht `BOEM`.
-   [ ] Er verschijnen meerdere sterretjes.
-   [ ] De sterretjes bewegen uit elkaar.
-   [ ] De sterretjes verdwijnen weer.

**Bewaar je project opnieuw.** In stap 3 maak je er een complete show
van.

------------------------------------------------------------------------

# Stap 3 -- De grote vuurwerkshow

**Doel:** maak een show met meerdere vuurpijlen, verschillende kleuren
en een feestelijke finale.

### Opdracht

Bouw verder op stap 2:

1.  Laat het vuurwerk op verschillende plekken verschijnen.
2.  Gebruik minstens drie verschillende kleuren.
3.  Laat de vuurpijlen niet allemaal tegelijk vertrekken.
4.  Speel een passend geluid af.
5.  Eindig met een grote finale.

### Voorbeeldcode: meerdere vuurpijlen

Je kunt de code van de vuurpijl aanpassen zodat hij op verschillende
plekken start:

``` scratch
wanneer op groene vlag wordt geklikt
herhaal (5) keer
    ga naar x: (willekeurig getal tussen (-180) en (180)) y: (-150)
    maak grootte (30) %
    wis grafische effecten
    toon
    herhaal (20) keer
        verander y met (8)
        wacht (0.03) seconden
    einde
    verberg
    zend signaal [BOEM v]
    wacht (0.7) seconden
einde
zend signaal [FINALE v]
```

### Code voor de finale

Maak eventueel een aparte sprite `Finale`. Laat die reageren op het
bericht `FINALE`.

``` scratch
wanneer ik signaal [FINALE v] ontvang
herhaal (3) keer
    zend signaal [BOEM v]
    wacht (0.3) seconden
einde
```

*Tip:* Wil je meerdere explosies tegelijk? Laat je `Sterretje`-sprite
bij ieder `BOEM`-bericht nieuwe klonen maken. Je kunt ook verschillende
explosiesprites maken, bijvoorbeeld een ronde explosie en een stervorm.

### Maak de show persoonlijk

Kies zelf: - Een naam voor je vuurwerkshow. - Een mooie nachtelijke
achtergrond. - Minstens drie kleuren. - Een begin, een middenstuk en een
finale. - Een geluid of muziekje uit de Scratch-geluidsbibliotheek.

### Eindcontrole

-   [ ] Mijn show heeft een duidelijk begin.
-   [ ] Er zijn meerdere vuurpijlen.
-   [ ] Ik gebruik minstens drie kleuren.
-   [ ] Er zijn meerdere explosies.
-   [ ] Er is geluid.
-   [ ] Mijn show eindigt met een finale.
-   [ ] Ik heb mijn project opgeslagen.

------------------------------------------------------------------------

## Laat je vuurwerkshow zien!

Laat je project aan iemand zien. Vertel erbij:

1.  Wat heb je in stap 1 gemaakt?
2.  Wat heb je in stap 2 toegevoegd?
3.  Wat maakt jouw finale bijzonder?
4.  Welk onderdeel vond je het leukst om te programmeren?

## Voor de begeleider

**Mogelijke begeleiding per stap**

  -----------------------------------------------------------------------
  Stap                    Waar let je op?         Begrippen
  ----------------------- ----------------------- -----------------------
  1                       De sprite beweegt en    gebeurtenis, beweging,
                          verdwijnt.              herhaling

  2                       Een bericht start de    bericht, kloon,
                          explosie.               richting

  3                       De onderdelen vormen    variatie, timing,
                          samen een show.         combineren
  -----------------------------------------------------------------------

**Differentiëren** - **Extra hulp:** laat kinderen eerst één sterretje
maken dat omhooggaat en verdwijnt. Bouw daarna samen de explosie. -
**Extra uitdaging:** laat kinderen de startpositie, kleur en snelheid
met variabelen instellen. Maak bijvoorbeeld een variabele `kleur` of
`aantal sterretjes`.

**Belangrijk:** Scratch-codeblokken moeten in de editor op de juiste
plek aan elkaar worden gezet. De codevoorbeelden zijn een bouwplan;
namen van sprites, berichten en blokken moeten overeenkomen met de namen
in het eigen project.
