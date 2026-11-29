# Torino Real Estate Analysis

> **La geografia del prezzo immobiliare a Torino.**
> Un'analisi di regressione lineare su 756 immobili torinesi del 2023, che quantifica quanto il prezzo al m² sia spiegato dalle caratteristiche degli immobili e quanto dalla geografia, e individua i quartieri in cui il mercato si discosta sistematicamente dalle previsioni del modello.

---

## La domanda di ricerca

Quali caratteristiche dell'immobile e del territorio determinano il valore al m² a Torino, e dove il mercato sorprende rispetto alle previsioni del modello?

---

## Risultati chiave

### A Torino, nel 2023, il prezzo al m² è dominato dal "dove" più che dal "cosa"

Tre modelli annidati di regressione OLS scompongono il potere esplicativo del prezzo al m² in tre blocchi di variabili:

| Blocco | Variabili | R² incrementale |
|---|---|---|
| **Taglia dell'immobile** | superficie, bagni, posti auto, ultimo piano | **12,8%** |
| **+ Caratteristiche qualitative** | 8 amenità + tipologia (5 categorie) | **+11,3%** |
| **+ Geografia** | 36 quartieri normalizzati | **+45,0%** |
| **Modello completo M3** | tutti | **R² = 69,1%** |

Quasi due terzi del potere esplicativo viene dal solo blocco quartiere. La geografia conta da sola **quasi quattro volte** quanto le caratteristiche qualitative dell'immobile (amenità + tipologia).

### Le sorprese nei coefficienti

L'analisi multivariata smonta diversi effetti spuri emersi dalla sola correlazione bivariata:

- **La superficie inverte il segno.** Correlazione bivariata `+0,30`; coefficiente nel modello multivariato `−0,11% per m²` (p<0,001). Nel modello bivariato la superficie funzionava da proxy dei quartieri di pregio. Una volta controllato il quartiere, riemerge il *small unit premium* atteso.
- **Le amenità "popolari" si dissolvono.** I delta negativi controintuitivi di balcone (−9,1%), ultimo piano (−10,7%), fibra ottica (−6,7%), giardino comune (−10,8%) erano interamente confondimento con la zona: nel modello completo i loro coefficienti sono vicini a zero e non significativi.
- **Restano effetti veri:** numero di bagni (+13,8% per bagno), posto auto (+9,4%), portiere (+8,0%), cancello elettrico (+6,1%), premio dell'attico (+16,3% rispetto a un appartamento).
- **Una sorpresa irrisolta:** la cantina resta significativamente negativa (−8,0%) anche dopo il controllo per quartiere, contro l'ipotesi del confondimento puro.

### La mappa delle sorprese geografiche

A parità di immobile, il modello quantifica un range geografico di **+70% / −48%** rispetto a un riferimento mediano (Santa Rita):

- **In cima:** Via Roma (+70%), Cit Turin (+46%), Quadrilatero Romano (+44%), Gran Madre - Crimea (+42%), Piazza Solferino (+41%), Cittadella (+36%).
- **In fondo:** Falchera (−48%), Rebaudengo (−46%), Le Vallette (−42%), Barriera di Milano (−39%).
- **Una fascia intermedia di 13 quartieri** — fra cui Crocetta — ha residui non distinguibili da zero: in queste zone le caratteristiche dell'immobile spiegano già da sole il prezzo, senza un "premio di zona" aggiuntivo.

![Mappa delle sorprese geografiche](reports/figures/05_mappa_residui.png)

---

## Metodo

### Dataset

- **Fonte originale:** [Italy house prices](https://www.kaggle.com/datasets/tommasoramella/italy-house-prices) (Tommaso Ramella, Kaggle).
- **Subset:** Torino, anno 2023.
- **Pulizia (notebook 00):** filtri prezzo (30k–3M €), superficie (20–1000 m²), prezzo/m² (500–15k €/m²).
- **Deduplica (notebook 02):** rimossi 593 record duplicati di scraping (43,9% degli annunci) — verificati come tali tramite condivisione di `datetime` di scraping nel 76% dei casi. Il dataset di lavoro è di **756 immobili unici**, non 1.352 annunci.

### Modello

OLS con [statsmodels](https://www.statsmodels.org/) su `log(prezzo_mq)`. Variabile geografica come categorica con 36 livelli (mappatura artigianale ai quartieri ufficiali di Torino, baseline Santa Rita). Tipologia come categorica con 5 livelli (baseline `appartamento`).

### Diagnostica

VIF su tutte le variabili continue e amenità sotto la soglia 2,3 (no multicollinearità residua dopo il drop di `stanze` nella feature engineering). Test di Breusch-Pagan rivela eteroschedasticità lieve (F=1,80), Jarque-Bera rivela code pesanti dei residui (kurtosi 4,05): entrambe blande, non invalidano l'inferenza qualitativa, gestibili con errori standard robusti tipo HC3 se si volesse formalizzare l'analisi.

### Limiti

Quattro quartieri hanno numerosità < 8 (Falchera n=3, Le Vallette n=6, Barca n=7, Nizza Millefonti n=7) e i loro coefficienti vanno letti con cautela. Il dataset rappresenta annunci immobiliari, non prezzi di transazione effettivi. Il filtro temporale è ristretto al solo 2023.

---

## Struttura del repo

```
03-torino-real-estate-analysis/
├── README.md                    questo file
├── requirements.txt             dipendenze Python
├── .gitignore
├── data/
│   ├── raw/                     dati grezzi Kaggle (NON committati)
│   └── processed/
│       ├── torino_clean.csv             output notebook 00 (1352 × 35)
│       └── torino_model_ready.csv       output notebook 02 (756 × 16)
├── notebooks/
│   ├── 00_data_preparation.ipynb        costruzione del subset Torino
│   ├── 01_exploratory_analysis.ipynb    EDA descrittiva
│   ├── 02_feature_engineering.ipynb     pulizia, deduplica, mapping quartieri
│   └── 03_modeling.ipynb                modello OLS, diagnostica, mappa residui
├── models/
│   └── torino_ols_model.pkl     modello finale serializzato (statsmodels)
├── reports/
│   └── figures/                 figure principali del progetto
└── src/                         (placeholder per moduli helper)
```

---

## Come riprodurre l'analisi

```bash
# 1. Clona il repo
git clone https://github.com/RobertPaul07/Torino-RealEstate-Analysis.git
cd Torino-RealEstate-Analysis

# 2. Crea l'environment (consigliato conda con Python 3.11)
conda create -n torino-real-estate python=3.11
conda activate torino-real-estate
pip install -r requirements.txt

# 3. Scarica il dataset originale da Kaggle
# (https://www.kaggle.com/datasets/tommasoramella/italy-house-prices)
# e posiziona sale_clean.csv in data/raw/

# 4. Esegui i notebook in ordine
jupyter notebook
# poi 00 → 01 → 02 → 03
```

---

## Stack tecnico

- **Python 3.11**
- **pandas** per la manipolazione dati
- **statsmodels** per la regressione OLS e l'inferenza statistica
- **matplotlib** + **seaborn** per le visualizzazioni
- **numpy** per le trasformazioni numeriche

---

## Author

Robert Amariei — junior data analyst, in cerca di lavoro nel settore Data Science.

- 📧 robert.amariei.07@gmail.com

Progetto realizzato come portfolio dopo il completamento del corso "Analisi dei dati con Python" presso Davante (400 ore, marzo 2026).

---

## Licenza

Codice rilasciato sotto licenza MIT. Il dataset originale è soggetto ai termini di pubblicazione su Kaggle.
