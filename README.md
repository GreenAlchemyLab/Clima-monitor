# Clima Monitor

Un cruscotto sul cambiamento climatico che sta in un solo file HTML. Si apre nel browser, funziona anche offline e non richiede installazioni, account o build.

L'obiettivo non è mostrare il numero più allarmante, ma quello giusto: ogni valore dichiara da dove viene, quanto è recente e quanto è affidabile.

## Cosa contiene

| Sezione | Contenuto |
|---|---|
| **Dashboard** | 18 indicatori in 5 categorie: gas serra (CO₂, CH₄, N₂O, SF₆, temperatura), ozono stratosferico, criosfera e oceani, foreste e incendi, acque e plastica. Variazione su 10, 30, 50 anni o serie completa. |
| **Storico** | Grafici estesi per categoria. |
| **Responsabilità** | 8 classifiche per paese (emissioni totali, pro capite, cumulate dal 1850, da consumi, metano, deforestazione, plastica). Mostra come la posizione di uno stesso paese cambia a seconda della metrica. |
| **Foreste Europa** | Area forestale UE dal 1990, copertura per paese, incendi, e il confronto fra crescita in superficie e perdita di biomassa. |
| **Tempo profondo** | Paleoclima su scala logaritmica, dai carotaggi antartici fino all'Ordoviciano, con bande di incertezza e tipo di evidenza per ogni punto. |
| **Mappa live** | Eventi naturali in corso (NASA EONET, GDACS), vortici di plastica, 12 layer satellitari opzionali. |
| **Aria locale** | Qualità dell'aria oraria nella tua posizione (Copernicus CAMS via Open-Meteo). |
| **Fonti** | Stato di ogni fonte, frequenza di aggiornamento, latenza e limiti noti. |

Ogni indicatore ha una scheda che spiega cosa misura, cosa comporta se sale o scende e quali effetti concreti gli sono attribuiti, ognuno classificato per solidità dell'evidenza: **robusto**, **probabile** o **dibattuto**.

## Come usarla

Scarica `index.html` e aprilo nel browser. Oppure visita la versione pubblicata: `https://<tuo-utente>.github.io/clima-monitor/`

Su telefono si cambia sezione scorrendo con il dito a destra o a sinistra.

### Chiavi opzionali

L'app funziona senza chiavi. Due fonti aggiuntive si attivano dalle impostazioni:

- **NASA FIRMS MAP_KEY** (gratuita): hotspot termici da satellite delle ultime 24 ore, con copertura globale reale. Senza questa chiave la mappa mostra solo eventi segnalati, non tutti quelli esistenti.
- **Copernicus Sentinel Hub Instance ID** (gratuito): layer Sentinel-5P (NO₂, CH₄, CO, SO₂, ozono) e Sentinel-3 (temperatura del mare).

Le chiavi restano nel browser di chi le inserisce (localStorage) e non vengono mai inviate altrove.

## Da dove vengono i dati

Ogni numero porta un'etichetta di stato:

- **live**: scaricato ora dalla fonte;
- **cache**: scaricato in passato, cache scaduta;
- **locale**: valore di riferimento incluso nel file, usato quando la fonte non risponde o non offre un'API pubblica.

Fonti principali: NOAA Global Monitoring Laboratory, NASA GISTEMP v4, NSIDC Sea Ice Index, NASA GRACE/GRACE-FO, NASA Ozone Watch, FAO FRA, Global Forest Watch, Global Carbon Budget, Carbon Brief, Eurostat, Forest Europe/JRC, EFFIS, Our World in Data. Per il paleoclima: EPICA Dome C, CenCO₂PIP (*Science* 2023), PhanDA (Judd et al., *Science* 2024), Tierney et al. 2020.

L'elenco completo con link è nella sezione **Fonti** dell'app.

## Limiti dichiarati

- **"Tempo reale" è quasi sempre una semplificazione.** Lo sono davvero solo qualità dell'aria e hotspot termici. CO₂ e metano escono con settimane di ritardo, le foreste FAO ogni cinque anni.
- **I valori locali sono arrotondati** e servono per ordine di grandezza e tendenza. Per citazioni o analisi quantitative, scarica la serie originale dal link della fonte.
- **I dati locali sono stati verificati ad agosto 2026** e vanno aggiornati periodicamente: le classifiche per paese una volta l'anno, dopo il Global Carbon Budget di dicembre.
- **La plastica in mare è un modello, non una misura**, con un'incertezza di un ordine di grandezza.
- **Alcune fonti possono non rispondere dal browser** per restrizioni CORS. In quel caso l'app usa il valore locale e lo segnala nell'etichetta.

## Tecnologia

Un file HTML con CSS e JavaScript inline. Unica dipendenza esterna: [Leaflet](https://leafletjs.com/) da CDN per la mappa. Grafici in SVG scritti a mano.

## Licenza

Codice: MIT. I dati restano soggetti alle licenze delle rispettive fonti; le serie NOAA e NASA sono di pubblico dominio, quelle di Our World in Data e Carbon Brief sono CC BY.
