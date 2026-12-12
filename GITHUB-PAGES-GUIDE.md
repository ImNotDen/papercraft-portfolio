# Pubblicazione su GitHub Pages

## 1. Crea il repository pubblico
1. Accedi a GitHub e premi **New repository**.
2. Nome: `papercraft-portfolio`.
3. Imposta **Public** e crea il repository.
4. Non inizializzarlo con README se stai per caricare la cartella già completa (oppure scegli di mantenere il README e gestisci il conflitto).

## 2. Caricamento tramite interfaccia web
1. Apri il repository.
2. **Add file → Upload files**.
3. Trascina tutti i file e le cartelle del progetto mantenendo la struttura.
4. Includi `.nojekyll` (il file è vuoto; evita l'elaborazione Jekyll).
5. Premi **Commit changes**.

## 3. Alternativa: Git da terminale
Da PowerShell, nella cartella che contiene `papercraft-portfolio`:

```powershell
cd .\papercraft-portfolio
git init
git add .
git commit -m "Create PaperCraft Studio portfolio"
git branch -M main
git remote add origin https://github.com/[username]/papercraft-portfolio.git
git push -u origin main
```

Se il repository remoto ha già un commit non presente localmente, sincronizza prima in modo consapevole; non sovrascrivere file senza controllarli.

## 4. Attiva Pages
1. Repository → **Settings** → **Pages**.
2. In **Build and deployment**, seleziona **Deploy from a branch**.
3. Branch: `main`; folder: `/ (root)`.
4. Save.
5. Attendi il completamento del workflow Pages nella scheda **Actions**.

## 5. URL e sostituzioni
L'indirizzo atteso è:
`https://[username].github.io/papercraft-portfolio/`

Prima di pubblicare, sostituisci in `README.md`, `index.html` e nei metadati:
- `[username]`
- `[FIVERR_PROFILE_URL]`
- `[FIVERR_GIG_1_URL]`
- `[FIVERR_GIG_2_URL]`
- `[FIVERR_GIG_3_URL]`

Il placeholder canonical/OG URL va aggiornato all'URL effettivo. Il sito statico non richiede build né dipendenze.

## 6. `.nojekyll`
Il repository contiene già `.nojekyll` nella root. Mantienilo se pubblichi file statici e vuoi evitare la pipeline Jekyll predefinita.

## 7. Aggiornamenti
Modifica i file, poi:
- Web: **Add file → Upload files** oppure apri il file → matita → commit.
- Git: `git add .`, `git commit -m "Update portfolio"`, `git push`.
Pages pubblica automaticamente il nuovo commit; controlla Actions in caso di ritardo/errori.

## 8. Test
- Apri il sito da telefono e desktop; verifica menu, card, FAQ, focus da tastiera e link.
- Controlla che non restino placeholder tra parentesi quadre.
- Test gratuiti: Lighthouse in Chrome DevTools, PageSpeed Insights, W3C HTML Validator, WAVE Web Accessibility Evaluation Tool.
- Verifica OG image con strumenti di anteprima social disponibili; la cache delle piattaforme può richiedere tempo per aggiornarsi.
- Non inserire token, password, IP privati, file di configurazione di produzione o dati di clienti nel repository pubblico.
