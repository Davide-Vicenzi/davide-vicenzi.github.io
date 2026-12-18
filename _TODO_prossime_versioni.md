# Prossime versioni del sito

Roadmap di lavoro, ricavata il 18/12/2026 dalle note del vecchio progetto su Claude e confrontata con il codice attuale. Qui restano solo i punti non ancora fatti.

Il nome inizia con un trattino basso: GitHub Pages (Jekyll) esclude questi file dal sito pubblicato, come `software/_template.html`. Il file resta comunque leggibile nel repository, che è pubblico.

## Da fare

- [ ] Verificare l'anteprima del sito con il LinkedIn Post Inspector (immagine `og-image.png`, titolo e descrizione).
- [ ] Casi studio e testimonianze: solo quando c'è materiale reale e l'autorizzazione dei clienti.
- [ ] Lazy loading delle immagini: c'è in `software/budget-planner.html` e `software/vesta.html`, manca in `index.html` e nelle altre pagine software.
- [ ] Bassa priorità: minificazione di CSS e JavaScript, versione PWA.
- [ ] Possibile sezione sul Bitcoin come interesse personale, non come proposta di pagamenti.
- [ ] Possibile self-hosting su Raspberry Pi 4 con Nginx o Caddy e DNS dinamico, senza modifiche al codice del sito.

## Lezioni imparate

- Per i controlli visivi usare Playwright con Chromium headless: wkhtmltoimage non regge variabili CSS, Grid, `clamp()` e `color-mix()`.
- Niente animazioni di comparsa allo scroll in JavaScript: si sono rivelate inaffidabili. Animazione CSS solo sull'hero, tutto il resto visibile di default.
