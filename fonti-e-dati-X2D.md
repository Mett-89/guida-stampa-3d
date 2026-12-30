# Fonti e dati verificati

Dati tecnici usati nella guida, ciascuno con la fonte e la data di consultazione.

**Stato:**
- **certo**: dato riportato da una pagina ufficiale del produttore;
- **dedotto**: dato da una recensione o da fonti non ufficiali, oppure in contrasto tra due pagine ufficiali;
- **da verificare**: dato non trovato o non confermato.

Le pagine del sito e del wiki Bambu Lab non si possono leggere in modo automatico. I dati sono stati ricavati il 28/12/2026 dagli estratti dei motori di ricerca, limitati ai domini ufficiali `bambulab.com`, `wiki.bambulab.com` e `blog.bambulab.com`. Prima di ogni aggiornamento della guida conviene ricontrollarli aprendo le pagine nel browser.

Il 29/12/2026 sono stati consultati direttamente il [blog tecnico X2D](https://blog.bambulab.com/xcellence-made-simple-bambu-lab-presents-the-x2d/), la [descrizione dei due estrusori](https://blog.bambulab.com/two-extruders-one-purpose-what-is-x2d-direct-drive-extrusion-and-auxiliary-extrusion/), la tabella dei filamenti sotto indicata e la guida di Claude [H]. Le pagine wiki X2D non erano accessibili per una seconda verifica diretta. Per la sicurezza generale si vedano [NIOSH, stampa 3D a filamento](https://www.cdc.gov/niosh/docs/2024-103/), [Vigili del Fuoco, allarme fuoco](https://www.vigilfuoco.it/servizi-ai-cittadini/sicurezza-nel-quotidiano/allarme-fuoco) e [numero di emergenza 112](https://www.vigilfuoco.it/emergenza-112).

---

## 1. Bambu Lab X2D: specifiche

| Dato | Valore | Stato | Fonte |
|---|---|---|---|
| Uscita | Aprile 2026, seconda generazione della serie X | certo | [Blog Bambu Lab: presentazione X2D](https://blog.bambulab.com/xcellence-made-simple-bambu-lab-presents-the-x2d/) |
| Testina | Due ugelli: **sinistro = principale**, a estrusione diretta (direct drive); **destro = ausiliario** | certo | [Blog: Direct Drive Extrusion e Auxiliary Extrusion](https://blog.bambulab.com/two-extruders-one-purpose-what-is-x2d-direct-drive-extrusion-and-auxiliary-extrusion/), [Wiki: introduzione all'estrusore ausiliario](https://wiki.bambulab.com/en/x2d/manual/auxiliary-extruder-intro) |
| Volume di stampa, ugello principale | 256 × 256 × 260 mm | certo | [Specifiche tecniche X2D](https://bambulab.com/en/x2d/specs) |
| Volume di stampa, ugello ausiliario e zona comune ai due ugelli | 235,5 × 256 × 256 mm | certo | [Specifiche tecniche X2D](https://bambulab.com/en/x2d/specs) |
| Volume indicato in alcune pagine del negozio | 256 × 256 × 256 mm | dedotto (pagine non coerenti) | [Negozio Bambu Lab](https://us.store.bambulab.com/products/x2d) |
| Temperatura massima dell'ugello | 300 °C | certo | [Specifiche tecniche X2D](https://bambulab.com/en/x2d/specs) |
| Temperatura massima del piatto | 120 °C | certo | [Specifiche tecniche X2D](https://bambulab.com/en/x2d/specs) |
| Temperatura massima della camera, riscaldata attivamente | 65 °C | certo | [Specifiche tecniche X2D](https://bambulab.com/en/x2d/specs) |
| Filtrazione | Prefiltro G3, filtro HEPA H12, strato a carboni attivi di guscio di cocco; filtrazione di COV e particolato | certo | [Pagina prodotto X2D](https://bambulab.com/en/x2d), [Specifiche](https://bambulab.com/en/x2d/specs) |
| Rete | Wi-Fi dual band; porta Ethernet assente | certo | [Specifiche tecniche X2D](https://bambulab.com/en/x2d/specs) |
| Ugelli e piatto in dotazione | Due ugelli da 0,4 mm in acciaio temprato, piatto PEI testurizzato | dedotto (recensione) | [TechRadar, recensione](https://www.techradar.com/pro/bambu-lab-x2d-3d-printer-review) |
| Peso e dimensioni | Circa 16,25 kg; 392 × 406 × 478 mm | dedotto (recensione) | [TechRadar, recensione](https://www.techradar.com/pro/bambu-lab-x2d-3d-printer-review) |
| Stampa da chiavetta USB o scheda microSD | Non confermato per la X2D | da verificare | — |
| Passaggi della calibrazione al primo avvio | Non trovati sulle pagine ufficiali | da verificare | — |

## 2. Materiali e ugelli sulla X2D

| Materiale | Ugello principale (sinistro) | Ugello ausiliario (destro) | AMS | Stato | Fonte |
|---|---|---|---|---|---|
| PLA | Sì | Sì, consigliato (escluso PLA Aero) | Sì | certo | [Compatibilità filamenti X2D](https://wiki.bambulab.com/en/x2d/manual/filament-compatibility), [Estrusore ausiliario](https://wiki.bambulab.com/en/x2d/manual/auxiliary-extruder-intro) |
| PETG | Sì | Le pagine ufficiali non concordano: «consigliato» nelle specifiche, «con cautela» nella pagina sull'ausiliario. Nella guida: **con cautela** | Sì | dedotto (contrasto tra fonti) | [Specifiche](https://bambulab.com/en/x2d/specs), [Estrusore ausiliario](https://wiki.bambulab.com/en/x2d/manual/auxiliary-extruder-intro) |
| TPU | Per gli esercizi usare solo il principale. Controllare il diametro richiesto per il grado specifico | Il blog cita «TPU for AMS» con cautela anche per l’ausiliario. La guida adotta la scelta prudenziale del principale | Verificare il modello di AMS e il grado. Per il TPU generico usare la bobina esterna | dedotto (indicazioni diverse fra varianti) | [Guida TPU X2D](https://wiki.bambulab.com/en/x2d/manual/tpu-printing-guide), [Estrusori X2D](https://blog.bambulab.com/two-extruders-one-purpose-what-is-x2d-direct-drive-extrusion-and-auxiliary-extrusion/) |
| ABS, ASA, nylon | Supportati dalla macchina grazie alla camera riscaldata. Verificare le condizioni di impiego e le regole del luogo di lavoro. | — | — | certo (compatibilità) | [Blog: presentazione X2D](https://blog.bambulab.com/xcellence-made-simple-bambu-lab-presents-the-x2d/) |

**Confronto fra filamenti Bambu Lab.** Dati del [Bambu Filament Guide](https://cdn1.bambulab.com/filament/filament-guide/wksdyyzd8n9/filament-guide-en.pdf) consultato il 29/12/2026. La tabella riguarda il piatto PEI liscio. Le temperature indicative cambiano con la superficie, il prodotto e il profilo. Controllare sempre la scheda della bobina reale.

| Variante | Ugello | Piatto PEI liscio | Temperatura di deformazione sotto carico a 0,45 MPa |
|---|---|---|---|
| PLA | 190–230 °C | 55–65 °C | 57 °C |
| PETG HF | 230–260 °C | 60–80 °C | 69 °C |
| TPU 95A HF | 220–240 °C | 30–45 °C | Dato assente |

I valori generici riportati nel [wiki](https://wiki.bambulab.com/en/general/filament-guide-material-table) possono differire da quelli della singola variante. La temperatura di deformazione è un risultato di laboratorio. Per l’essiccazione seguire la scheda del prodotto e le istruzioni dell’apparecchio usato.

**Essiccazione con l'AMS 2 Pro (se presente):**
- massimo 65 °C, raggiungibili solo con temperatura ambiente sopra i 25 °C;
- PLA 45-55 °C per 6-8 h;
- il TPU potrebbe non asciugarsi del tutto;
- prima di essiccare materiali che vanno scaldati di più, togliere PLA e TPU dall'AMS.

Stato: certo. Fonte: [Essiccazione AMS 2 Pro e AMS HT](https://wiki.bambulab.com/en/ams-2-pro/manual/drying-function).

**Calore che risale lungo l'ugello (heat creep) e sportello aperto con il PLA:**
- regola generale Bambu: la camera deve restare almeno 10 °C sotto la temperatura di transizione vetrosa del filamento. Con il PLA si consiglia di aprire lo sportello o togliere il coperchio superiore e, se possibile, abbassare la temperatura del piatto. Stato: certo (regola generale). Fonte: [Wiki: heat creep](https://wiki.bambulab.com/en/filament-acc/filament/heat-creep);
- un'indicazione specifica per la X2D non è stata trovata. Stato: da verificare.

## 3. Manutenzione X2D

| Attività | Frequenza | Stato | Fonte |
|---|---|---|---|
| Filtro dell'aria (carboni attivi) | Circa ogni 1.440 ore di stampa; subito se molto contaminato | certo | [Sostituzione del filtro aria P2S/X2D](https://wiki.bambulab.com/en/p2s/maintenance/replace-air-filter), [Manutenzione periodica X2D](https://wiki.bambulab.com/en/x2d/maintenance/periodic-maintenance) |
| Pulizia degli assi X e Y | Ogni mese con più di 5 ore di stampa al giorno; ogni 2 mesi con 1-5 ore al giorno | certo | [Pulizia e lubrificazione assi XYZ P2S/X2D](https://wiki.bambulab.com/en/p2s/maintenance/lubricate-x-y-z-axis) |
| Pulizia della lente della videocamera | Ogni 6 mesi, prima con materiali volatili | certo | [Manutenzione periodica X2D](https://wiki.bambulab.com/en/x2d/maintenance/periodic-maintenance) |
| Altre voci (piatto, ugelli, ventole) | Non lette nel dettaglio | da verificare | [Manutenzione periodica X2D](https://wiki.bambulab.com/en/x2d/maintenance/periodic-maintenance) |

## 4. Rete e cloud

- La **modalità solo LAN** («LAN Only») si attiva dalle impostazioni di rete della stampante. Disattiva le funzioni cloud, l'app Bambu Handy e la cronologia delle stampe. Stato: certo. Fonti: [Guida alla connessione di rete](https://wiki.bambulab.com/en/h2/manual/h2d-network-connection-guide), [Controllo remoto in Bambu Studio](https://wiki.bambulab.com/en/software/bambu-studio/remote-control).

## 5. Claude 3D Builds

Fonti, lette il 28/12/2026:
- [H] [Get started with Claude 3D Builds](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)
- [C] [Introducing Claude 3D Builds](https://claude.com/changelog/design-3d-parts-in-claude) (21/12/2026)
- [R] [Turn ideas into physical objects with Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds) (21/12/2026)

| Dato | Valore | Fonte |
|---|---|---|
| Stato e piani | Beta, piani Pro, Max e Ultra. Team ed Enterprise non sono citati | H, C, R |
| Impostazione da attivare | «Create and edit files» (prima «Cloud code execution and file creation»), in Impostazioni → Capabilities | H |
| Avvio | In chat: «Use 3D Builds to …». Dalla barra laterale (web e app desktop): «+» accanto a «Your library» o «Artifacts», poi «3D Builds», a volte sotto «More». Link diretto: `claude.ai/new/3d-builds` | H, C, R |
| Dispositivi | Funziona meglio da web e app desktop; disponibile anche nelle app iOS e Android. Su iPhone, iPad e Safari serve la versione 26.2 o successiva | H |
| Lingua | Pulsanti e menu in inglese; in chat si può scrivere in italiano | H |
| Input | Testo, foto, schizzi; file STEP (fino a 400 MB), STL, 3MF, OBJ; in chat anche DXF e SVG. Gli altri formati CAD vanno prima esportati in STEP | H |
| Strumenti | Build it, Parts (misure esatte), Change, Edit by hand, Update, Measure, Section, Explode, versioni (Restore this version), Try it (simulazione), Stress tests (su richiesta in chat) | H |
| Simulazione | Stime. Lo stress test verifica una parte alla volta e non considera giunti, ribaltamento, urti improvvisi e, forse, il riempimento interno. Ciò che può far male se si rompe va verificato da una persona qualificata | H |
| Esportazione | Share → Export: STL (solo forma), 3MF (con colori e impostazioni), STEP (per altri CAD, senza cronologia; le mesh non si esportano in STEP). In alternativa Build it → scelta della stampante → Download 3MF | H |
| Dati residui nello STEP | Uno STEP può conservare dati di una parte cancellata: per le parti riservate meglio STL o 3MF | H |
| Limiti | Niente armi, anche repliche e modellini; niente personaggi protetti da copyright; i progetti grandi sono lenti, soprattutto su telefono; un progetto consuma più dei limiti di utilizzo di una chat normale | H, R |
| Consiglio ufficiale per le richieste | «Tell Claude what the object is for, any sizes it has to fit, and how you plan to make it.» (Spiega a cosa serve l'oggetto, a quali misure deve adattarsi e come pensi di realizzarlo.) | H |

Non presenti nelle fonti: tolleranze, orientamento di stampa, spessori minimi, elenco delle stampanti supportate, politica sui dati.

## 6. Video verificati

Tutti i video sono stati verificati il 28/12/2026 con l'endpoint oEmbed di YouTube, che conferma titolo e canale; durata e data di pubblicazione sono lette dalla pagina del video. Nessun video è dei canali ufficiali Bambu Lab o Anthropic: per questi argomenti la ricerca non ne ha trovati. Il minuto utile non è indicato perché i video non sono stati visionati.

| Modulo | Titolo | Canale | Durata | Pubblicato | Lingua | ID |
|---|---|---|---|---|---|---|
| 1 | Come funziona la stampa 3D con Modellazione a deposizione fusa (FDM)? | Xometry EMEA & APAC | 2:59 | 17/09/2024 | IT | `842yRh8V9NU` |
| 1 | Come funziona una stampante 3D? – Corso Digital Fabrication, lezione 4 | paolo aliverti | 5:30 | 06/11/2014 | IT | `zRUgyfW6Cps` |
| 2 | How to Unbox and Set Up the Bambu Lab X2D (Full Beginner Guide) | The Boundless Brothers | 20:45 | 17/11/2026 | EN | `SfPtMt8kWQE` |
| 2 | Bambu Lab X2D Combo (AMS 2 Pro): Full Unboxing and setup | Hackology (Dr-Hack) | 19:07 | 29/11/2026 | EN | `A8K2p5Z9QHU` |
| 3 | Corso Completo Bambu Studio per Principianti #1 – Configurazione e prime impostazioni | Il Progettista Meccanico | 14:06 | 05/06/2026 | IT | `qlpNwquNq3s` |
| 3 | I fondamentali di Bambu Studio – per chi inizia adesso | Carlo Blumer | 41:10 | 08/11/2026 | IT | `YLdZAnDavzI` |
| 4 | Bambu Lab X2D AMS Combo Setup Guide: Unboxing to First Print! | Austin's Lab | 15:52 | 12/05/2026 | EN | `hoJL1epcXxU` |
| 5 | Anthropic Just Launched Claude 3D Builds (Everything You Need to Know) | Bart Slodyczka | 13:12 | 22/12/2026 | EN | `IVl_aaBqCnU` |
| 5 | Claude 3D Builds: Describe a Broken Part, Get a File You Can Print | WAiBOT | 9:41 | 24/12/2026 | EN | `qBvY80lDtFI` |
| 6 | PLA vs PETG – Quale filamento scegliere? Test e considerazioni | 3Dcraft.it | 3:15 | 16/11/2020 | IT | `O6SAs98M1TY` |
| 6 | PLA vs PETG vs TPU: The Only Filament Guide Beginners Need | The Model Agency | 7:00 | 14/10/2026 | EN | `Ok6lh4-c4gs` |
| 7 | Le basi della stampa 3D – Supporti di stampa | Help3D | 5:27 | 01/02/2017 | IT | `hYdEYcgraD8` |
| 8 | Tinkercad Tutorial: Come usare Tinkercad da zero | LemonPower21 | 6:01 | 14/03/2026 | IT | `eA7CcwlLkDo` |
| 8 | Cos'è TinkerCAD? Come si usa? – lezione 1 | paolo aliverti | 6:53 | 30/12/2017 | IT | `uUaMfz7zumo` |

## 7. Altri dati usati nella guida

| Dato | Stato | Fonte |
|---|---|---|
| Il piano gratuito di Onshape è solo per uso non commerciale e rende pubblici i documenti | dedotto (da ricontrollare nella fase 2) | [Prezzi Onshape](https://www.onshape.com/en/pricing) |
| Plugin QGIS DEMto3D: la versione 4.x richiede QGIS 4, la 3.7 funziona con QGIS 3.30-3.99 | dedotto (da ricontrollare nella fase 2) | [DEMto3D 3.7](https://plugins.qgis.org/plugins/DEMto3D/version/3.7/) |

## 8. Podcast dei capitoli

I file in `audio/` sono generati con Google NotebookLM (Audio Overview, formato «deep dive», in italiano). Per ogni podcast l'unica fonte è il testo del modulo così come appare nella guida, estratto il 30/12/2026. Le istruzioni chiedono di non aggiungere dati tecnici assenti dalla fonte, ma l'audio non è stato riascoltato per intero: eventuali scostamenti dal testo vanno segnalati e prevale il testo scritto. Ricodifica in AAC mono a 48 kbps.

| Modulo | File | Durata |
|---|---|---|
| 0 · Sicurezza | `audio/modulo-0.m4a` | 15 min |
| 1 · Come funziona la FDM | `audio/modulo-1.m4a` | 15 min |
| 2 · Conoscere la X2D | `audio/modulo-2.m4a` | 20 min |
| 3 · Bambu Studio e MakerWorld | `audio/modulo-3.m4a` | 21 min |
| 4 · Prima stampa guidata | `audio/modulo-4.m4a` | 27 min |
| 5 · Claude 3D Builds | `audio/modulo-5.m4a` | 15 min |
| 6 · Materiali | `audio/modulo-6.m4a` | 17 min |
| 7 · Parametri di stampa | `audio/modulo-7.m4a` | 17 min |
| 8 · Tinkercad | `audio/modulo-8.m4a` | 17 min |

## 9. Simulazioni ed esercizi

Consultazione del 29/12/2026. Le quote sono esempi geometrici. Gli schemi mostrano i principi di funzionamento e non riproducono il G-code della stampante.

- Modulo 0. Classificazione dei rischi, emissioni e lettura della scheda di sicurezza (16 sezioni, secondo il Regolamento REACH) da [NIOSH](https://www.cdc.gov/niosh/docs/2024-103/). Durata del filtro a carboni dalla manutenzione periodica X2D (sezione 3). Le ore annue di stampa sono esempi di calcolo.
- Modulo 1, esempi svolti. Densità del PLA assunta pari a circa 1,24 g/cm³ (valore tipico, dedotto: varia con il prodotto). Larghezza della traccia di 0,42 mm, 2 pareti, 3 e 5 strati pieni e riempimento al 15% sono valori di esempio, da confrontare con il profilo reale. Le formule per sporgenze e gradini sono relazioni geometriche; la soglia dei 45° è una regola pratica.
- Modulo 1. [Prusa, layer e perimetri](https://help.prusa3d.com/it/article/layer-e-perimetri_1748) e [riempimento](https://help.prusa3d.com/it/article/riempimento_42). L’ultimo strato ridotto è una convenzione del simulatore per raggiungere la quota di 4 mm.
- Modulo 3. Formati, licenze e anteprima: descrizione generale di Bambu Studio e delle sigle Creative Commons ([licenze CC](https://creativecommons.org/licenses/?lang=it)). Costi, orari e misure del fermacavo sono esempi di calcolo; il fattore 25,4 è la conversione pollici-millimetri.
- Modulo 6. Temperature e HDT dalla tabella Bambu Lab (sezione 2); essiccazione con AMS 2 Pro dalla pagina ufficiale. I prezzi delle bobine (20, 22 e 30 €/kg) e i pesi dei pezzi sono valori di esempio. Igroscopicità e infragilimento sono indicazioni generali, da confrontare con la scheda della variante.
- Modulo 5. Strumenti, formati, limiti ed esportazione dalla guida di Claude [H] e dall’articolo [R] (sezione 5). Le misure del cavo, i giochi e i tre giri di correzione sono esempi.
- Modulo 7. Pesi del cubo con tre pareti o riempimento al 30% calcolati con lo stesso metodo semplificato del modulo 1. I valori del confronto A, B e C sono ipotetici. Il confronto fra pareti e riempimento segue le indicazioni generali di Prusa su [perimetri](https://help.prusa3d.com/it/article/layer-e-perimetri_1748) e [riempimento](https://help.prusa3d.com/it/article/riempimento_42).
- Modulo 4. Fasi di stampa e lettura del primo strato da indicazioni generali sulla stampa FDM e da Prusa, [problemi del primo strato](https://help.prusa3d.com/it/article/problematiche-primo-layer_1804). I passaggi di calibrazione della X2D restano da verificare sul manuale (sezione 1). Durate e misure della voce di diario sono esempi.
- Modulo 8. Comandi di Tinkercad dalle [lezioni ufficiali](https://www.tinkercad.com/learn/designs). Spessore minimo dei tratti come relazione geometrica con la larghezza della traccia; il restringimento dei fori stampati è un’indicazione generale, da verificare con un provino.
- Modulo 9. FreeCAD, [quote nello schizzo](https://www.freecad.org/news/tutorial-on-view-parameters/) e [operazioni di estrusione e tasca](https://www.freecad.org/news/tutorial-multiple-operations-from-a-single-sketch/). Il configuratore della vaschetta applica le dimensioni in millimetri e genera la geometria direttamente nella pagina. Il volume utile di 106 cm³ è il prodotto delle misure interne (86 × 56 × 22 mm); margini, espressioni e casi svolti sono esempi.
- Modulo 10. [Prusa, progettare per la stampa 3D](https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135). I giochi per lato e le tre misure proposte sono esempi da provare sul materiale e sul profilo scelti. Le cause del restringimento dei vuoti (allargamento della traccia, angoli interni arrotondati, primo strato, ritiro) sono indicazioni generali sulla stampa FDM. Le letture dei tre provini e lo scostamento sistematico di circa −0,15 mm dell’esempio svolto sono ipotetici. Risoluzione dei calibri: indicazione generale, dipende dal modello. Il comportamento dei fori orizzontali (sommità che cede) e la sommità a goccia sono indicazioni generali di progettazione per FDM; i valori della scheda dei giochi riprendono l’esempio dei tre provini.
- Modulo 14. Schemi originali e ipotesi di controllo basati su Prusa, [primo strato](https://help.prusa3d.com/it/article/problematiche-primo-layer_1804), [deformazioni](https://help.prusa3d.com/article/warping_2011), [fili fra pareti](https://help.prusa3d.com/it/article/fili-e-perdite-dallugello_1805), [sottoestrusione](https://help.prusa3d.com/it/article/sotto-estrusione_2007), [base allargata](https://help.prusa3d.com/article/elephant-foot-compensation_114487), [supporti](https://help.prusa3d.com/it/article/materiale-di-supporto_1698) e [umidità](https://help.prusa3d.com/it/article/essiccare-il-filamento_332086). Per le istruzioni relative alla macchina valgono i manuali X2D. Il metodo in cinque passi, la tabella «quando compare il difetto», il diario del portacavi e i tre casi sono esempi didattici con valori ipotetici; lo smusso di circa 0,5 mm contro la base allargata è una regola pratica da verificare con un provino.
