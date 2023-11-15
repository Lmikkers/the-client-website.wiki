## Deeltaak layout CSS
Stukje code + uitleg en foto van het resultaat

## Stuk code b-RAIN landingspagina

Hieronder zie je een screenshot van een stukje van de landingspagina, daaronder zie je de code.

<img width="500" alt="Scherm­afbeelding 2023-10-13 om 00 40 10" src="https://github.com/Lmikkers/the-client-website/assets/94455811/874c835c-6bc1-40aa-90b5-8840bd6d88c6">



<img width="500" alt="Scherm­afbeelding 2023-10-13 om 00 41 46" src="https://github.com/Lmikkers/the-client-website/assets/94455811/ede55568-9968-4694-b679-b5f0b76ab75b">



> het lukte me niet om het als code toe te voegen


### HEADER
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


```
