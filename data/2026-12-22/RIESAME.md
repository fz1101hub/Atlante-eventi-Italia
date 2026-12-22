# Riesame del 22 dicembre 2026

Proposte da valutare: né il Google Sheets LIVE né lo snapshot del 21/12 sono stati modificati.

## Metodo e limiti
- Controlli automatici su tutti i 1.105 record. Il sito pubblico coincide con lo snapshot (ID, nome, data, città).
- Aperte le fonti indicate per tutti i 410 record futuri o senza giorni precisi. Esito riga per riga in `verifiche.csv`.
- "DATA PRESENTE" significa che uno script ha trovato la data del catalogo sulla pagina fonte. **Non** è una rilettura umana di sede, programma o stato dell'evento.
- "CONFERMATO" significa che la pagina è stata letta per quel record. "Testo della pagina letto" riguarda la data e il testo che la circonda, non il programma.
- I 695 eventi conclusi non sono stati riverificati. L'assenza di una call volontari non prova che non esista.

## Esito dei 410 record
| Esito | Record |
|---|---|
| Data presente sulla pagina fonte (automatico) | 146 |
| Confermato, testo della pagina letto | 145 |
| Confermato sulla pagina ufficiale | 51 |
| Data cambiata | 9 |
| Non più in calendario | 4 |
| Conflitto tra fonti | 2 |
| Riscontrato solo tramite ricerca | 5 |
| Data non trovata sulla pagina fonte | 9 |
| Fonte non raggiungibile | 16 |
| Senza giorni precisi | 23 |

## Correzioni proposte
| ID | Evento | Catalogo | Fonte ufficiale oggi |
|---|---|---|---|
| 474 | Osservatorio Digital for Kids & Teens | 08/06 | **17/06** |
| 477 | Osservatorio Food Sustainability | 17/06 | **08/06** |
| NUOVO-003 | Richmond AI Business Forum | 25–27/05 | **16–18/05** |
| 115 | Future Week Torino | 24–30/05 | **7–12/06** |
| RIC-ATL-20261021B-011 | Retail Institute, Phygital Customer Journey | 24/03 | **13/04** |
| RIC-ATL-20261021C-006 | Retail Institute, Retail Media | 15/04 | **20/05** |
| AMP-B4-096 | VITE IV | 8–12/03 | **8–11/03** |
| RIC-20261018-008 | ECSML | 8–10/02 | **7–10/02** |
| AMP-B5-138 | FAST 2027 | 30/05–03/06 | **19–23/05** (contraddice la nota LIVE: chiedere conferma) |

## Da chiarire con gli organizzatori
- Non più in calendario: FLL 3-8 Canazei 24/01, FLL 3-8 Mestre 07/02, FLL K-2 Verona 10/04, Q-Linkup Europe 26–28/01. Non risultano annullamenti dichiarati.
- Conflitti: Italia Nomad Fest (fine 14 o 15/03), NetZero Milan (26–27 o 27–28/10).
- Learning More Festival 26–28/02: il sito mostra solo il 2026 e nessuna fonte riporta il 2027.
- Fibre Horizons 17–18/03: la homepage annuncia "new dates and location", una sottopagina conferma ancora le date.
- Start Cup Lombardia, Piemonte Valle d'Aosta e Palermo 2026: periodo trascorso, finale da registrare.
- AI Heroes 12/11 (RIC-ATL-20261031-003): data confermata, ma il sito indica città e sede da definire; il catalogo dice Bologna.
- Advanced Design Conference, Como 18–19/07: date confermate, ma nel programma i giorni della settimana non corrispondono al 2027.
- EBAday compare due volte (77 e RIC-20261018-014), già annotato nel LIVE.

La prima versione di questo riesame, basata sulla sola ricerca, segnalava ItaliaSec (381) a Roma. **Era sbagliato:** il sito indica Milano, 13–14/04, come il catalogo.

## Nuovi eventi proposti
`nuovi-eventi-proposti.csv` contiene 240 eventi 2027 assenti dal catalogo (18 colonne più `tipo_riscontro` e `note`). ID, ambito e priorità sono provvisori.
- Prima ricerca: 43 eventi. Seconda ricerca: 91, di cui molti sono edizioni 2027 di serie già in catalogo solo per il 2026. Terza ricerca, sul volontariato: 13. Quarta ricerca: 93 (ID 148–240).
- Dei primi 147, 137 hanno la data su una fonte dell'organizzatore o una scheda TED; 10 su stampa, aggregatori o fonti miste. Dei 93 della quarta ricerca, 85 hanno una fonte dell'organizzatore e 8 una fonte secondaria. Il tipo è indicato nel file.
- Sei hanno solo il mese: cinque conferenze GrUSP e Rome AI Festival.
- La seconda ricerca ha coperto il calendario AEFI 2027, le pagine dei 636 record senza edizione 2027 (516 indirizzi; almeno 27 non leggibili, tra cui Codemotion, Italian Insurtech Summit, Forbes e Start Cup Emilia-Romagna; sugli altri ricerca automatica di date 2027) e ricerche per tema. Non è un censimento completo.

Il file Excel per aggiornare il LIVE (schede in formato 43 colonne, correzioni, call volontari, punti da decidere) è consegnato a parte: gli Excel sono esclusi dalla repository.

## Quarta ricerca (eventi in presenza, senza webinar)
- **Siti prima non letti:** cercati per nome e presso altri enti. Nessuna data 2027 trovata per Codemotion Milano, Italian Insurtech Summit, Start Cup, PNI, Digital Design Days e AWS Summit Milano. Le date Forbes vengono solo dalla ricerca.
- **Pagine controllate solo da uno script:** riletti i 153 eventi ad alta priorità; 145 confermati, 8 non leggibili o senza data visibile. Restano 146 record, quasi tutti a priorità media o bassa, con il solo controllo automatico.
- **Organizzatori:** 283 siti di università, camere di commercio, parchi scientifici, incubatori, ordini e associazioni; 238 leggibili.
- **Community tech:** 86 pagine Eventbrite (22 città e nazionali), Meetup in 10 città, Luma in 5, Google Developer Groups e Cloud Native.
- **Convegni scientifici:** elenchi internazionali filtrati per l'Italia, date poi cercate sui siti ufficiali. Escluse le conferenze seriali presenti solo negli aggregatori.
- Molti gruppi locali pubblicano gli incontri poche settimane prima: per il 2027 è visibile soprattutto il primo trimestre.
- Nuova call volontari con modulo aperto: **Milano Blockchain Week**, 20–22/05. SFSCON (Bolzano, 12–13/11) raccoglie volontari da settembre.

## Volontariato
Terza ricerca: aperti 316 siti di eventi 2027 (305 leggibili) e altri 341 di festival e TEDx (212 leggibili), seguendo i link per volontari. I moduli raggiungibili sono stati aperti, mai inviati.

**Con scadenza**
1. **Festival Internazionale del Giornalismo**, Perugia 14–17/04: **31/12/2026**.
2. **Convegno Nazionale di Acustica**, Caserta 14–16/04: **15/02/2027**, under 35 con esperienza in acustica.
3. **Far East Film Festival**, Udine 23/04–01/05: **22/03/2027**.
4. **La Guarimba**, Amantea 7–12/08: **01/04/2027**.
5. **Dialoghi di Pistoia**, 21–23/05: **10/04/2027**, studenti di 4ª–5ª superiore e universitari.
6. **RE 2027**, Milano 23–27/08 (già in catalogo): **22/05/2027**.

**Aperte o dichiarate, scadenza non indicata:** Bonanni a Tutti (8/01), Trieste Film Festival (15–23/01), TEDxForlì (14/02), Fa' la cosa giusta! (5–7/03), Sguardi Altrove (marzo, date in conflitto), TEDxGiarre (1–2/04), Maker Faire Trieste (22–23/05), PyCon Italia (2–5/06), WAVES '27 (2–9/06), Festival del Fundraising (14–16/06), Ferrara Buskers Festival (25–29/08), TEDxFrosinone (data da annunciare).

**Non ancora aperte:** Checkout Summit (gennaio), INTER-NOISE, Wave by Vento, Rome Future Week, Bergamo Film Meeting (il modulo online è quello chiuso del 2026), Festivaletteratura.

**Da confermare per il 2027:** TEDxVenezia, TEDxBenevento, TEDxBergamo, To The Peak, Asolo Art Film Festival, Buk Festival, Trento Film Festival, Biografilm, Festival della Mente.

**Aggiornamenti proposti a schede esistenti:** Festival del Fundraising (69), Fa' la cosa giusta! (AMP-B2-053), Checkout Summit (RIC-ATL-20261021D-002), Wave by Vento (225). Dettagli nel file Excel.

Limiti: 129 siti di festival e 11 di eventi in catalogo non hanno risposto; le call pubblicate solo sui social non sono state cercate.
