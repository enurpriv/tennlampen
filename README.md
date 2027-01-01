# Tenn lampen 💡

**Adresse:** https://enurpriv.github.io/tennlampen/  
**Delekopi (uten GitHub):** https://tennlampen.enurr.workers.dev, oppdateres av seg selv ved hver fletting

## Hva programmet gjør
Et rolig logikkspill. Du snur ledningsbiter til strømmen går fra batteriet fram til alle lampene.
Strømmen gnistrer gjennom ledningene, og lampene blinker på.

- **Uendelig mange brett:** maskinen lager nye brett selv. Den legger først en riktig ledningsvei og vrir så bitene, så alle brett kan alltid løses.
- **Blir litt vanskeligere etter hvert:** flere lamper, 🎚️ brytere (fra nivå 6), flere batterier med egne farger som ikke må røre hverandre (fra nivå 9) og ⚙️ tannhjul-biter som snur seg sammen (fra nivå 14). Hvert 5. nivå etter 10 er en rolig pustepause.
- **12 stemninger:** solskinn, sirkus, skog, skattegrotte, kjærlighet, stormnatt, spøkelsesslott, julenatt, verdensrommet, havbunnen, høstkveld og nordlys, med vær og liv i bakgrunnen.
- **Hjelp og statistikk:** den gule «?»-knappen oppe til høyre viser regler, tips, litt historie og din statistikk.
- **💬 Gi tilbakemelding** nederst i «?»-vinduet: feil, forslag, ros eller annet, med valgfri e-post. Sendes til en egen mottaker og blir en sak i et privat repo. Ingenting fra spillet følger med.
- **👍 Tommel opp** ved siden av tilbakemeldingsknappen. Bare programnavnet sendes, og antallet vises på Enurs verksted.
- **📖 Lampe-Lises historier:** etter fem løste brett, og så med 8 til 15 brett imellom, dukker det opp en ekstra lampe. Trykk på den og få en historie med kilde, ofte med bilde. «Les mer» åpner en lengre utgave. 30 i alt, ingen kommer to ganger, og de samles i menyen ☰.
- **Ingen stress:** ingen klokke. «Hint» setter én bit riktig når du står fast.
- Gå tilbake ett eller tre nivåer, velg nivå i menyen, lag et nytt brett på samme nivå, eller start helt på nytt med nye brett. Spillet husker hvor du var.

## Filer
| Fil | Hva den er |
| --- | --- |
| `index.html` | Hele spillet: brettmaker, tegning, lyd og temaer |
| `historier.js`, `bilder/` | De 30 historiene og bildene til dem. Lages fra historiebanken og rettes der, ikke her |
| `manifest.json` | Navn, farge og ikon når spillet installeres som app |
| `sw.js` | Gjør at spillet kan installeres og spilles uten internett |
| `icon-192.png`, `icon-512.png` | App-ikonet |
| `.github/workflows/del-cloudflare.yml` | Lager delekopien og legger den ut på Cloudflare av seg selv ved hver fletting |

## Status
**Versjon 1.12** (står nederst i hjelpevinduet under den gule «?»-knappen). Tallet økes ved hver endring som legges ut.

Ferdig og spillbar. Kan installeres som app på mobilen.

23.12.2026: ❓-knapp oppe til høyre med regler, idé, tips, historie og statistikk, signaturen «Et Enur-spill», flere slags feiringer (fyrverkeri, lyskjede, stjerneregn) og lyspære-figuren Lampe-Lise som reagerer på det som skjer.

25.12.2026: Versjon 1.1 – gul «?»-knapp, versjonsnummer ved signaturen og automatisk delekopi på Cloudflare.

27.12.2026: Versjon 1.3 – 💬-knapp for tilbakemelding med skjema og takk, og ny hjelpefane «Tilbakemelding».

27.12.2026: Versjon 1.4 – knappen for tilbakemelding er flyttet inn i «?»-vinduet, og toppen er som før. «Skjønner!» er fjernet, for ✕ gjør det samme.

27.12.2026: Versjon 1.5 – ny hjelpefane «Personvern» som forteller hva som lagres, telles og sendes. Skjemaet sier nå også at land følger med.

29.12.2026: Versjon 1.6 – 👍 ved siden av tilbakemeldingsknappen, og et avsnitt om det under «Personvern».

30.12.2026: Versjon 1.7 – «Hvem har laget dette?» nederst i hjelpefanen «Personvern».

30.12.2026: Versjon 1.8 – ny hjelpefane «Hvem står bak?», med lenke til Enurs verksted.

31.12.2026: Versjon 1.9 – rester av feiringen ble liggende på skjermen på Android (Samsung Fold). Nå tømmes hele feiringsflaten og himmelen i hvert bilde. «Din statistikk» er flyttet fra «?» til menyen ☰.

1.1.2027: Versjon 1.10 – Lampe-Lises historier: en ekstra lampe av og til, med en historie når du tenner den.

1.1.2027: Versjon 1.11 – ny hjelpefane «Vis på TV», som forklarer hvordan skjermen vises på TV fra telefon og nettbrett.

1.1.2027: Versjon 1.12 – «Les mer» på alle 30 historiene, og to nye bilder.

Del av Runes programsamling – se startsiden https://enurpriv.github.io

## Besøkstelling (fra versjon 1.2)
Bare delekopien teller besøk, med Cloudflare Web Analytics (sidevisninger, land og type enhet, ikke hvem).
Jobben `.github/workflows/del-cloudflare.yml` setter inn kodelinjen og et avsnitt under «Personvern» i hjelpen der `index.html` har merkene `telling-hjelp` og `telling-kode`.
Adressen på GitHub teller ingenting. Tom `TELLEKODE` i jobben slår tellingen av.
