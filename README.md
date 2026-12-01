# Popolazione dei comuni italiani per fasce d'età

Residenti per fascia di età al 1° gennaio, dal 2019 al 2026 (edizione 2026), ai confini dei comuni di oggi.

## File

| File | Righe | Contenuto |
|---|---|---|
| `eta-scolare-comuni-2019-2026.csv` | 63152 | Età scolare nei comuni: un comune per anno |
| `piccoli-comuni-2019-2026.csv` | 7894 | Piccoli comuni: una riga per comune |
| `struttura-eta-2019-2026.csv` | 64200 | Struttura per età: comuni, province, regioni e Italia, un'area per anno |
| `eta-0-4-comuni-2019-2026.csv` | 63152 | Bambini da 0 a 4 anni nei comuni: un comune per anno |

## Colonne

### `eta-scolare-comuni-2019-2026.csv`

| Colonna | Contenuto |
|---|---|
| `codice_istat` | Codice ISTAT del comune (6 cifre, testo) |
| `comune` | Nome del comune |
| `sigla_provincia` | Sigla della provincia |
| `provincia` | Nome della provincia |
| `regione` | Nome della regione |
| `anno` | Anno: residenti al 1° gennaio di quell'anno |
| `eta_0_2` | Residenti da 0 a 2 anni |
| `eta_3_5` | Residenti da 3 a 5 anni |
| `eta_6_10` | Residenti da 6 a 10 anni |
| `eta_11_13` | Residenti da 11 a 13 anni |
| `eta_14` | Residenti di 14 anni |
| `territorio_variato` | si se il territorio del comune è cambiato in parte dal 2019, altrimenti no |

### `piccoli-comuni-2019-2026.csv`

La classe di ampiezza è un raggruppamento di comunidb, non l'elenco ufficiale dei piccoli comuni previsto dalla Legge 158/2017.

| Colonna | Contenuto |
|---|---|
| `codice_istat` | Codice ISTAT del comune (6 cifre, testo) |
| `comune` | Nome del comune |
| `sigla_provincia` | Sigla della provincia |
| `provincia` | Nome della provincia |
| `regione` | Nome della regione |
| `residenti_2019` | Residenti al 1° gennaio del primo anno |
| `residenti_2026` | Residenti al 1° gennaio dell'ultimo anno |
| `variazione` | Residenti dell'ultimo anno meno residenti del primo anno |
| `variazione_pct` | La stessa variazione in percentuale del primo anno, a un decimale |
| `classe_ampiezza` | Classe di ampiezza per residenti al 1° gennaio dell'ultimo anno (raggruppamento comunidb) |
| `over85_supera_under15_2019` | si se nel primo anno i residenti di 85 anni e più superavano quelli sotto i 15 |
| `over85_supera_under15_2026` | si se nell'ultimo anno i residenti di 85 anni e più superano quelli sotto i 15 |
| `territorio_variato` | si se il territorio del comune è cambiato in parte dal 2019, altrimenti no |

### `struttura-eta-2019-2026.csv`

| Colonna | Contenuto |
|---|---|
| `livello` | Livello della riga: comune, provincia, regione o italia |
| `codice` | Codice ISTAT dell'area (6, 3 o 2 cifre, testo; vuoto per l'Italia) |
| `comune` | Nome del comune (righe dei comuni) |
| `sigla_provincia` | Sigla della provincia (righe di comuni e province) |
| `provincia` | Nome della provincia (righe di comuni e province) |
| `regione` | Nome della regione (tutte le righe tranne l'Italia) |
| `anno` | Anno: residenti al 1° gennaio di quell'anno |
| `eta_0_14` | Residenti da 0 a 14 anni |
| `eta_15_64` | Residenti da 15 a 64 anni |
| `eta_65_piu` | Residenti di 65 anni e più |
| `eta_85_piu` | Residenti di 85 anni e più |
| `territorio_variato` | si se il territorio del comune è cambiato in parte dal 2019, altrimenti no (solo righe dei comuni) |

### `eta-0-4-comuni-2019-2026.csv`

I residenti di 0-4 anni al 1° gennaio sono un indicatore della natalità, non il numero dei nati.

| Colonna | Contenuto |
|---|---|
| `codice_istat` | Codice ISTAT del comune (6 cifre, testo) |
| `comune` | Nome del comune |
| `sigla_provincia` | Sigla della provincia |
| `provincia` | Nome della provincia |
| `regione` | Nome della regione |
| `anno` | Anno: residenti al 1° gennaio di quell'anno |
| `eta_0_4` | Residenti da 0 a 4 anni |
| `territorio_variato` | si se il territorio del comune è cambiato in parte dal 2019, altrimenti no |

## Metodo

I dati vengono dai file ISTAT POSAS (popolazione residente per età al 1° gennaio) di ogni anno, ai confini dei comuni di oggi. I codici rinumerati sono riportati a quelli attuali e i comuni soppressi sono sommati a quello in cui sono confluiti.

si: il territorio del comune è cambiato in parte dal 2019, quindi le cifre degli anni precedenti riguardano un'area diversa.

Anni stimati da ISTAT: 2026. ISTAT sostituisce poi la stima con il dato definitivo, che un'edizione successiva riporta quando ISTAT l'ha pubblicato.

## Licenza e citazione

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Fonte: comunidb.it, elaborazione su dati ISTAT

il link a comunidb.it è gradito, non obbligatorio

- DOI (tutte le edizioni): https://doi.org/10.5281/zenodo.24729054
- DOI di questa edizione: https://doi.org/10.5281/zenodo.24729055
- Articolo: https://comunidb.it/notizie/italia-perde-oltre-1-milione-di-under-15-in-7-anni

CAP, PEC, email, indirizzo e codici catastale e fiscale sono nel file Base: https://comunidb.it

## English

Residents by age band on 1 January, 2019 to 2026 (edition 2026), mapped to today's municipal boundaries.

## Files

| File | Rows | Content |
|---|---|---|
| `eta-scolare-comuni-2019-2026.csv` | 63152 | School ages by municipality: one municipality per year |
| `piccoli-comuni-2019-2026.csv` | 7894 | Small municipalities: one row per municipality |
| `struttura-eta-2019-2026.csv` | 64200 | Age structure: municipalities, provinces, regions and Italy, one area per year |
| `eta-0-4-comuni-2019-2026.csv` | 63152 | Children aged 0 to 4 by municipality: one municipality per year |

## Columns

### `eta-scolare-comuni-2019-2026.csv`

| Column | Content |
|---|---|
| `codice_istat` | ISTAT municipality code (6 digits, text) |
| `comune` | Municipality name |
| `sigla_provincia` | Province abbreviation, as written on addresses (MI, VE) |
| `provincia` | Province name |
| `regione` | Region name |
| `anno` | Year: residents counted on 1 January of that year |
| `eta_0_2` | Residents aged 0 to 2 |
| `eta_3_5` | Residents aged 3 to 5 |
| `eta_6_10` | Residents aged 6 to 10 |
| `eta_11_13` | Residents aged 11 to 13 |
| `eta_14` | Residents aged 14 |
| `territorio_variato` | si when the municipality's territory partly changed since 2019, otherwise no |

### `piccoli-comuni-2019-2026.csv`

The size class is comunidb's grouping, not the official list of small municipalities under Law 158/2017.

| Column | Content |
|---|---|
| `codice_istat` | ISTAT municipality code (6 digits, text) |
| `comune` | Municipality name |
| `sigla_provincia` | Province abbreviation, as written on addresses (MI, VE) |
| `provincia` | Province name |
| `regione` | Region name |
| `residenti_2019` | Residents on 1 January of the first year |
| `residenti_2026` | Residents on 1 January of the last year |
| `variazione` | Residents of the last year minus residents of the first year |
| `variazione_pct` | The same change in percent of the first year, rounded half up to one decimal |
| `classe_ampiezza` | Size class by residents on 1 January of the last year (comunidb's grouping) |
| `over85_supera_under15_2019` | si when residents aged 85 or more outnumbered those under 15 in the first year |
| `over85_supera_under15_2026` | si when residents aged 85 or more outnumber those under 15 in the last year |
| `territorio_variato` | si when the municipality's territory partly changed since 2019, otherwise no |

### `struttura-eta-2019-2026.csv`

| Column | Content |
|---|---|
| `livello` | Level of the row: comune (municipality), provincia (province), regione (region) or italia |
| `codice` | ISTAT code of the area (6, 3 or 2 digits, text; empty for Italy) |
| `comune` | Municipality name (municipality rows) |
| `sigla_provincia` | Province abbreviation (municipality and province rows) |
| `provincia` | Province name (municipality and province rows) |
| `regione` | Region name (every row except Italy) |
| `anno` | Year: residents counted on 1 January of that year |
| `eta_0_14` | Residents aged 0 to 14 |
| `eta_15_64` | Residents aged 15 to 64 |
| `eta_65_piu` | Residents aged 65 or more |
| `eta_85_piu` | Residents aged 85 or more |
| `territorio_variato` | si when the municipality's territory partly changed since 2019, otherwise no (municipality rows only) |

### `eta-0-4-comuni-2019-2026.csv`

Residents aged 0-4 at 1 January are an indicator of births, not the number of births.

| Column | Content |
|---|---|
| `codice_istat` | ISTAT municipality code (6 digits, text) |
| `comune` | Municipality name |
| `sigla_provincia` | Province abbreviation, as written on addresses (MI, VE) |
| `provincia` | Province name |
| `regione` | Region name |
| `anno` | Year: residents counted on 1 January of that year |
| `eta_0_4` | Residents aged 0 to 4 |
| `territorio_variato` | si when the municipality's territory partly changed since 2019, otherwise no |

## Method

The figures come from ISTAT's yearly POSAS files (resident population by age on 1 January), mapped to today's municipal boundaries. Renumbered codes are mapped to the current ones and suppressed municipalities are summed into the one they joined.

si: the municipality's territory partly changed since 2019, so earlier figures cover a different area.

Years that are ISTAT estimates: 2026. ISTAT later replaces an estimate with final figures, which a later edition carries once ISTAT has published them.

## Licence and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Fonte: comunidb.it, elaborazione su dati ISTAT

A link to comunidb.it is welcome, not required.

- DOI (all editions): https://doi.org/10.5281/zenodo.24729054
- DOI of this edition: https://doi.org/10.5281/zenodo.24729055
- Article: https://comunidb.it/notizie/italia-perde-oltre-1-milione-di-under-15-in-7-anni

Postal codes, PEC, email, address and cadastral and tax codes are in the Base file: https://comunidb.it
