# Riesame del 22 dicembre 2026

Proposte da valutare: né il Google Sheets LIVE né lo snapshot del 21/12 sono stati modificati.

## Metodo e limiti
- Controlli automatici su tutti i 1.105 record. Il sito pubblico coincide con lo snapshot (ID, nome, data, città).
- Aperte le fonti indicate per tutti i 410 record futuri o senza giorni precisi. Esito riga per riga in `verifiche.csv`.
- Le 291 date trovate prima solo da uno script sono state poi rilette: nessun record resta con il solo controllo automatico.
- "CONFERMATO" significa che la pagina è stata letta per quel record. "Testo della pagina letto" riguarda la data e il testo che la circonda, non il programma.
- I 695 eventi conclusi non sono stati riverificati. L'assenza di una call volontari non prova che non esista.

## Esito dei 410 record
| Esito | Record |
|---|---|
| Confermato, testo della pagina letto | 313 |
| Confermato sulla pagina ufficiale | 51 |
| Data cambiata | 12 |
| Non più in calendario | 4 |
| Conflitto tra fonti | 1 |
| Riscontrato solo tramite ricerca | 4 |
| Riscontrato su fonte secondaria | 1 |
| Data non trovata sulla pagina fonte | 1 |
| Senza giorni precisi | 23 |

## Correzioni proposte
| ID | Evento | Catalogo | Fonte ufficiale oggi |
|---|---|---|---|
| 474 | Osservatorio Digital for Kids & Teens | 08/06 | **17/06** |
| 477 | Osservatorio Food Sustainability | 17/06 | **08/06** |
| NUOVO-003 | Richmond AI Business Forum | 25–27/05 | **16–18/05** |
| 74 | Learning More Festival, Modena | 26–28/02 | **02–04/04** (sito del festival, 24/12) |
| 115 | Future Week Torino | 24–30/05 | **7–12/06** |
| RIC-ATL-20261021B-011 | Retail Institute, Phygital Customer Journey | 24/03 | **13/04** |
| RIC-ATL-20261021C-006 | Retail Institute, Retail Media | 15/04 | **20/05** |
| AMP-B4-096 | VITE IV | 8–12/03 | **8–11/03** |
| RIC-20261018-008 | ECSML | 8–10/02 | **7–10/02** |
| AMP-B5-138 | FAST 2027 | 30/05–03/06 | **19–23/05** (contraddice la nota LIVE: chiedere conferma) |
| 278 | NetZero Milan | 27–28/10 | **26–27/10** (fine da riconfermare) |
| RIC-20261018-011 | EUCYS 2027, Genova | 21–25/09 | **21–26/09** |

## Da chiarire con gli organizzatori
- Non più in calendario: FLL 3-8 Canazei 24/01, FLL 3-8 Mestre 07/02, FLL K-2 Verona 10/04, Q-Linkup Europe 26–28/01. Non risultano annullamenti dichiarati.
- Fibre Horizons 17–18/03: la homepage annuncia "new dates and location", una sottopagina conferma ancora le date.
- Start Cup Lombardia, Piemonte Valle d'Aosta e Palermo 2026: periodo trascorso, finale da registrare.
- AI Heroes 12/11 (RIC-ATL-20261031-003): data confermata, ma il sito indica città e sede da definire; il catalogo dice Bologna.
- Advanced Design Conference, Como 18–19/07: date confermate, ma nel programma i giorni della settimana non corrispondono al 2027.
- EBAday compare due volte (77 e RIC-20261018-014), già annotato nel LIVE: vedi l'audit del 25/12.

La prima versione di questo riesame, basata sulla sola ricerca, segnalava ItaliaSec (381) a Roma. **Era sbagliato:** il sito indica Milano, 13–14/04, come il catalogo.

## Nuovi eventi proposti
`nuovi-eventi-proposti.csv` contiene 559 eventi 2027 assenti dal catalogo (18 colonne più `tipo_riscontro` e `note`). ID, ambito e priorità sono provvisori.
- Prima ricerca: 43 eventi. Seconda ricerca: 91, di cui molti sono edizioni 2027 di serie già in catalogo solo per il 2026. Terza ricerca, sul volontariato: 13. Quarta ricerca: 93 (ID 148–240). Quinta ricerca, sui festival culturali: 319 (ID 241–559).
- Dei primi 147, 137 hanno la data su una fonte dell'organizzatore o una scheda TED; 10 su stampa, aggregatori o fonti miste. Dei 93 della quarta ricerca, 85 hanno una fonte dell'organizzatore e 8 una fonte secondaria. Il tipo è indicato nel file.
- Sei hanno solo il mese: cinque conferenze GrUSP e Rome AI Festival.
- La seconda ricerca ha coperto il calendario AEFI 2027, le pagine dei 636 record senza edizione 2027 (516 indirizzi; almeno 27 non leggibili, tra cui Codemotion, Italian Insurtech Summit, Forbes e Start Cup Emilia-Romagna; sugli altri ricerca automatica di date 2027) e ricerche per tema. Non è un censimento completo.

Il file Excel per aggiornare il LIVE (schede in formato 43 colonne, correzioni, call volontari, punti da decidere) è consegnato a parte: gli Excel sono esclusi dalla repository.

## Quarta ricerca (eventi in presenza, senza webinar)
- **Siti prima non letti:** cercati per nome e presso altri enti. Nessuna data 2027 trovata per Codemotion Milano, Italian Insurtech Summit, Start Cup, PNI, Digital Design Days e AWS Summit Milano. Le date Forbes vengono solo dalla ricerca.
- **Pagine controllate solo da uno script:** riletti i 153 eventi ad alta priorità; 145 confermati, 8 non leggibili o senza data visibile. I 146 record rimasti (gli 8 compresi) sono stati riletti dopo: vedi sotto.
- **Organizzatori:** 283 siti di università, camere di commercio, parchi scientifici, incubatori, ordini e associazioni; 238 leggibili.
- **Community tech:** 86 pagine Eventbrite (22 città e nazionali), Meetup in 10 città, Luma in 5, Google Developer Groups e Cloud Native.
- **Convegni scientifici:** elenchi internazionali filtrati per l'Italia, date poi cercate sui siti ufficiali. Escluse le conferenze seriali presenti solo negli aggregatori.
- Molti gruppi locali pubblicano gli incontri poche settimane prima: per il 2027 è visibile soprattutto il primo trimestre.
- Nuova call volontari con modulo aperto: **Milano Blockchain Week**, 20–22/05. SFSCON (Bolzano, 12–13/11) raccoglie volontari da settembre.

## Quinta ricerca (festival culturali 2027, 24/12/2026)
- **Copertura:** tutte le 2.413 schede di TrovaFestival, con apertura dei siti ufficiali (circa 1.880 leggibili su 2.400), FestivalFinder, calendario AFIC, calendari comunali e ricerche per tema.
- **Risultato:** 319 festival con periodo 2027 pubblicato: 261 con fonte dell'organizzatore, 58 con fonte secondaria (schede FestivalFinder e Festhome, TrovaFestival, stampa, calendari di settore). 17 hanno solo il mese (19 prima dell'audit).
- **Verifica delle 72 fonti secondarie:** cercati uno per uno il sito ufficiale, i bandi e la stampa. 20 date confermate dall'organizzatore, una corretta (UP TO YOU, Bergamo: 16–23/05 invece di 17–23/05). Le altre 52 restano secondarie: il sito non riporta ancora i giorni 2027 o non è leggibile.
- **Da ricontrollare per primi:** Kilowatt (16 o 17/07), SEGNI Mantova, Dominio Pubblico e Italia Film Fedic (periodo 2027 diverso dalle ultime edizioni), SiciliAmbiente (sede in discussione). Le schede FestivalFinder possono essere superate: per Faito Doc il bando ufficiale indica altre date.
- **Aggiunti durante la verifica:** Alkantara Fest, Noci Film Fest, Nextones, Catalysi, Stramurales, Quindici minuti di riflessione (ID 554–559), tutti da FestivalFinder.
- **Esclusi:** rassegne di concerti singoli, stagioni teatrali, sagre, eventi all'estero.
- **Senza date 2027 al 24/12:** tra gli altri Cortona On The Move, Torino Film Festival, Festa del Cinema di Roma, Spoleto, Ypsigrock, Internazionale a Ferrara. Molti annunciano le date in primavera: non è un censimento definitivo.
- **Call volontari 2027 aperte:** Bolzano Film Festival (scadenza 15/02), Celebrazioni Voltiane a Como (31/01 per marzo, 30/04 per maggio–ottobre), EuroPride Torino (scadenza non indicata).
- **Annunciate:** Torino Fringe (marzo), Kilowatt (marzo–aprile), pordenonelegge (maggio), Calabria Movie.
- Per altri 16 festival la pagina volontari c'è, ma è ferma al 2026, chiusa o senza anno.

## Rilettura dei 146 record rimasti
Letta la data nel testo della pagina e controllata la città; dove la fonte non si apriva, usata un'altra pagina ufficiale o il calendario AEFI. **145 date confermate, 1 non supportata dalla fonte.** Nessuna data cambiata. Da sistemare:
- **AI 4 Future – Finale WMF (430), 12/06:** la pagina colloca la fase finale solo all'AI Festival di Milano; al WMF (10–12/06) le finaliste partecipano soltanto. Scheda da rivedere.
- **AI 4 Future – Finale AI Festival (429), 12/02:** il festival è l'11–12/02, il giorno della finale non è indicato.
- **Procurement Forum (RIC-ATL-20261031B-007), 08/04:** il sito indica Magna Pars, il catalogo Hotel nhow.
- **MLISE (AMP-B2-057), 9–12/06:** il sito indica Milano ovunque; il conflitto con Napoli non risulta più.
- **SICUREZZA (101) e HostMilano:** siti non leggibili da qui, date lette nel calendario AEFI.

## Verifica dei 33 eventi incerti
Cercate altre pagine ufficiali quando quella indicata in catalogo non si apriva o non riportava la data. **24 confermati, 2 date da correggere, 5 con riscontro solo indiretto, 1 probabilmente ritirato, 1 ancora in conflitto.**
- **NetZero Milan (278):** 26–27/10 invece di 27–28/10. Il sito ufficiale, visto solo tramite ricerca, indica 26–27 nella home e 26–28 in un'altra pagina.
- **EUCYS (RIC-20261018-011):** 21–26/09 invece di 21–25/09, secondo la co-organizzatrice FAST.
- **Macfrut N.E.X.T. (AMP-B1-018):** data confermata; la fiera è a Rimini, non a Cesena.
- **Retail Insight (RIC-ATL-20261021C-007):** pagina rimossa e voce «Privato»; il 20/05 è ora occupato da un altro corso.
- **Global Game Jam Napoli, Messina e Bari:** sedi nella mappa ufficiale, giorni locali non confermati.
- **EAGE Digital, InterSystems Healthcare Conference:** date solo da ricerca o da un portale di eventi.
- **AI 4 Future – Finale WMF (430):** conflitto invariato, vedi sopra.
- Risolti: Italia Nomad Fest (6–14/03). Learning More Festival risultava 26–28/02 sul portale turistico di Modena; il 24/12 il sito del festival indica 2–4/04: vedi correzioni.

## Volontariato
Terza ricerca: aperti 316 siti di eventi 2027 (305 leggibili) e altri 341 di festival e TEDx (212 leggibili), seguendo i link per volontari. I moduli raggiungibili sono stati aperti, mai inviati.

Stati aggiornati con l'audit del 25/12/2026. Nessuna candidatura inviata.

**Aperte con scadenza**
1. **Festival Internazionale del Giornalismo**, Perugia 14–17/04: **31/12/2026**; cerca chi fa foto o video.
2. **Celebrazioni Voltiane**, Como marzo–ottobre: **31/01/2027** per marzo, **30/04/2027** per maggio–ottobre.
3. **Convegno Nazionale di Acustica**, Caserta 14–16/04: **15/02/2027**, under 35 con esperienza in acustica.
4. **Bolzano Film Festival**, 9–17/04: **15/02/2027**; un'altra pagina dice 1/03, meglio la data più vicina.
5. **Far East Film Festival**, Udine 23/04–01/05: **22/03/2027**.
6. **La Guarimba**, Amantea 7–12/08: **01/04/2027**.
7. **Dialoghi di Pistoia**, 21–23/05: **10/04/2027**, studenti di 4ª–5ª superiore e universitari.
8. **INTER-NOISE**, Padova 22–25/08: **25/04/2027**, under 35 con esperienza in acustica.
9. **RE 2027**, Milano 23–27/08 (già in catalogo): **22/05/2027**.

**Aperte, scadenza non indicata:** Bonanni a Tutti (8/01), Trieste Film Festival (15–23/01), Sguardi Altrove (marzo, date in conflitto), TEDxGiarre (1–2/04), Milano Blockchain Week (20–22/05), Maker Faire Trieste (22–23/05), PyCon Italia (2–5/06), WAVES '27 (2–9/06), WMF (10–12/06), Festival del Fundraising (14–16/06), EuroPride Torino, Color Fest (11–13/08), Ferrara Buskers Festival (25–29/08), Milano Off Fringe (30/09–10/10), Catania Off Fringe (21–31/10), TEDxFrosinone (data da annunciare).

**In arrivo:** Checkout Summit (gennaio), Torino Fringe (marzo), Kilowatt (marzo–aprile), Festival della Mente (primavera), pordenonelegge (maggio), Calabria Movie e Bright Festival (annunciate).

**Da confermare o non ancora aperte:** 40 call, tra cui Fa' la cosa giusta! e TEDxForlì, prima segnate come aperte. L'elenco completo è nel file Excel e nella dashboard.

**Aggiornamenti proposti a schede esistenti:** Festival del Fundraising (69), WMF (65), Rome Future Week (119), Wave by Vento (225), Fa' la cosa giusta! (AMP-B2-053), Checkout Summit (RIC-ATL-20261021D-002), Private Equity Insights (RIC-ATL-20261220-006), EAGE Digitalization (RIC-ATL-20261220-044). Dettagli nel file Excel.

Limiti: 129 siti di festival e 11 di eventi in catalogo non hanno risposto; le call pubblicate solo sui social non sono state cercate.

## Audit del 25/12/2026
Tre revisioni indipendenti (dati, dashboard, call volontari), senza partire dalle conclusioni precedenti. Ogni rilievo è stato ricontrollato prima della correzione; le pagine delle call sono state rilette dal vivo.

**Dati**
- **Doppioni o fuori perimetro nel LIVE:** 77 (EBAday), 13 (G-Factor), 316 (Art Code), 416 (DSC Next, trasferito ad Amsterdam); 146 e 353 sono parti di eventi già in elenco. Proposta: toglierli dal foglio.
- **Titoli da correggere nel LIVE:** ItaliaSec (381) è a Milano; le tappe FIRST LEGO League di Cagliari e Fermo (419) hanno nel titolo una data diversa da quella della scheda.
- **Milano Off Fringe** (450): è la 9ª edizione, 30/09–10/10. **Catania Off Fringe** (433): 21–31/10.
- **Date ora segnate come discordanti:** Sguardi Altrove (136), WIAD (210), Cactus (373); già in catalogo Fibre Horizons (96), Advanced Design Conference e Private Equity Insights.
- **SICUREZZA e HostMilano:** la data viene dal calendario AEFI, quindi la fonte è secondaria.
- **Temi:** 9 forum Richmond erano classificati come cultura.

**Call volontari:** 72 controllate, 25 aperte. Sono risultate aperte INTER-NOISE, Color Fest, WMF e i due festival Off; non più aperte TEDxForlì e Fa' la cosa giusta!. Tre pagine non erano leggibili il 25/12: Festivaletteratura, Worldpackers (Italia Nomad Fest) e Private Equity Insights.

**Dashboard (privata):** corretti ricerca, conteggi e filtri; accessibilità portata oltre il livello AA delle WCAG, con contrasto del testo di almeno 7:1, uso completo da tastiera e tabelle alternative ai grafici. Non provata con lettori di schermo reali né con Safari.

**Sito pubblico:** 26 elementi hanno un nome accessibile diverso dal testo visibile (WCAG 2.5.3). Il codice del sito non è in questa repository, quindi non è stato corretto.
