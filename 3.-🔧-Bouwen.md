## b-RAIN Website
Ik heb de website gemaakt door gebruik te maken van een opbouw met een header, main en footer. Hieronder zal ik een paar stukjes van de code toelichten.

[https://lmikkers.github.io/the-client-website](https://lmikkers.github.io/the-client-website)

### HEADER
De header heb ik vooral opgebouwd in blokken, door gebruik te maken van display flex op de section en dan column, zodat het mooi onder elkaar komt te staan. Dit zie je ook voor het menu, die heeft wel een andere position, namelijk `postion: fixed` , zodat het menu altijd bovenaan blijft. Ik heb met `display: flex; justify-content: space-between; align-items: center;` ervoor gezorgd dat tussen de 2 blokken (logo en menu-items) ruimte komt, zodat het logo helemaal links staat en de menu-items helemaal rechts staan.

<img width="750" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/0fa43f35-1fc1-47cb-a46f-81ce30da9801">


**HMTL**

```
<header id="home">
        <nav class="menu">
            <div class="navContainer">
                <a class="logo" href="#home">b-RAIN</a>
                <ul>
                    <li><a href="#waarom">Waarom</a></li>
                    <li><a href="#brain">Waarom bRAIN</a></li>
                    <li><a href="#contact">Hoe doe je mee</a></li>
                    <li><a class="btn" href="#">Contact</a></li>
                </ul>
            </div>
        </nav>
        <section>
            <h1>Wees slim met ons water, be b-RAIN!</h1>
            <h2>Welkom bij b-RAIN, de toekomst van ons water.</h2>

            <div class="problemSolving">
                <img src="#" alt="icoontjes">
                <img src="#" alt="icoontjes">
                <img src="#" alt="icoontjes">
            </div>

            <a id="down" href="#waarom">scroll</a>
        </section>
    </header>

```

**CSS**

```

/* HEADER */
header section {
    padding-right: 6rem;
    padding-left: 6rem;
    padding-top: 4rem;
    height: calc(100vh - 4rem);
    background: var(--lg-bg);
    
    display: flex; /* hierbij gebruik ik display flex zodat ik de 3 blokken verticaal goed kan uitlijnen */
    flex-direction: column; /* zodat de kopjes onder elkaar gaan staan */
    justify-content: space-around;  /* hierdoor heeft alles even veel ruimte er tussen*/
}
header h1 {
    margin-top: 2em;
}
header h2 {
    color: var(--spat);
    margin-top: 0;
}

.problemSolving {
    width: 100%;
    display: grid; /* voor de 3 images/blokken gebruik ik grid zodat ik het mooi naast elkaar kan zetten */
    align-self: center;
    grid-template-columns: repeat(3, 1fr); /* hierdoor komen de 3 blokken naast elkaar te staan */
    grid-gap: 1em; /* door gap te gebruiken hoef ik geen margins er tussen te doen */
}
.problemSolving img {
    background: var(--spat);
    width: 100%;
    height: 24vw;
}
/* END HEADER */


/* MENU STYLE */
.menu{
    position: fixed; /* hierdoor blijft het menu altijd bovenaan staan */
    width: 100vw;
    height: 4rem;
    
    display: flex;
    /* justify-content: space-between; */
    justify-content: space-around;
    align-items: center;
    
    background: white;
    box-shadow: -1px 0 4px rgba(14, 55, 63, 0.15);
}
.menu ul {
    display: flex;
    list-style: none;
}
.menu ul li a {
    text-decoration: none;
    padding: 1rem 1.5rem;
    color: var(--spat);
    transition: all 0.3s ease;
    font-size: 1.25em;
}
.menu a:hover {
    color: var(--green);
}
.navContainer {
    display: flex;
    justify-content: space-between; /* zodat er ruimte tussen komt dus links logo helemaal rechts de menu kopjes */
    align-items: center;
    height: 80px;
    z-index: 1;
    width: 100%;
    margin: 0 auto;
    padding: 0 1.5em;
}
.logo {
    width: 3rem;
    height: 3rem;
    background: var(--spat);
}
/* END MENU STYLE */


```


### MAIN
Hieronder ga ik het stukje "wat is bRAIN" toelichten. 
Voor het eerste stukje met "wat is b-RAIN" heb ik een container om de article gedaan zodat er wat wit ruimte zit aan de zijdes, deze class kan opnieuw gebruikt worden, dit geld ook voor de andere classen hierop zoals: "contentBlock" en "imagesBlock".
Daaronder heb ik gebruik gemaakt van `display: flex;` en `display: grid;` om de blokken en afbeeldingen mooi uit te lijnen, zie code hieronder.

<img width="750" alt="image" src="https://github.com/Lmikkers/the-client-website/assets/94455811/76e8ba4a-b91f-4e78-8fca-98c104b46ddc">


```

<section id="waarom">
            <div class="container">
                <article class="contentBlock">
                    <h2>Wat is b-RAIN?</h2>
                    
                    <p>b-RAIN is de manier om zo optimaal mogelijk om te gaan met de neerslag rondom je huis. Met slimme technologie, gebaseerd op weersvoorspellingen, regelt ons product automatisch de hoeveelheid water in de regenton, zodat je altijd het meeste uit je waterreservoir haalt zonder er tijd aan kwijt te zijn.</p>
                    <p>Als de regenton vol zit en er is een hevige bui voorspeld, dan leegt de ton zich automatisch om de piekbui op te vangen.</p>
                    <p>Als er droogte voorspeld is, houdt de regenton zoveel mogelijk water vast. Dit water kan je op een optimaal moment inzetten, zoals het beregenen van groen of het wassen van je auto.</p>
                    <p>De b-RAIN app communiceert met onze slimme kraan en geeft je inzicht in hoeveel water er al bespaard is, wat de neerslagverwachting is en wanneer je je tuin het beste water kan geven.</p>
                    
                    <a href="#">Lees meer ></a>
                </article>
                <div class="imagesBlock">
                    <article class="image">
                        <img src="./assets/iconSpatwater.png" alt="">
                        <h3>Subtitle</h3>
                    </article>

                    <article class="image">
                        <img src="./assets/iconSpatwater.png" alt="">
                        <h3>Subtitle</h3>
                    </article>

                    <article class="image">
                        <img src="./assets/iconSpatwater.png" alt="">
                        <h3>Subtitle</h3>
                    </article>
                </div>
            </div>
        </section>

```


```

main section {
    padding: 8rem 0 4rem;
    display: flex;
    flex-direction: column; /* zodat de items onder elkaar gaan staan */
    margin: 0 auto;
}
main section:nth-child(even) { /* alle even sections krijgen een lichtgrijze achtergrond */
    background-color: var(--lg-bg);
}
main section .container { /* container als die erom heen zit l r wit ruimte en in midden door margin 0 auto */
    width: 80%;
    margin: 0 auto;
}
main section .btn {
    font-size: 1em;
}

section h2 {
    color: var(--spat);
}

.contentBlock {
    margin: 0 auto;
    width: 50%;
}
.contentBlock a {
    margin-top: 1em;
}

.imagesBlock { /* krijgt een grid, waardoor 3 blokken naast elkaar komen */
    margin-top: 4em;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: 1fr ;
    grid-gap: 4em;
}
.imagesBlock article {
    width: 100%;
    min-height: 50vmin; /* minimale hoogte viewport 50 */

    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
}
.imagesBlock article img {
    margin-bottom: 1em;
}

```

Responsive stukje:
Wanneer je op mobiel zit heb ik dat de grids naar 1 gaan en dat de contentBlock naar 100% gaat, zodat dit op mobiel beter te lezen is.

```

/* MOBIEL */
@media only screen and (max-width: 600px) {
    .contentBlock {
        width: 100%;
    }

    .imagesBlock,
    .problemSolving,
    .whyBrain article,
    .formWater,
    .formGrid {
        grid-template-columns: 1fr;
    }
}

```