# Primary schools by county in Kenya

**Counting schools and counting schools per person give very different maps.** Nairobi ranks 15th of 47 counties by number of primary schools, but last per person, with 1.9 per 10,000 people. Tharaka Nithi ranks 29th by number and first per person, with 13.9. The national figure is 6.6.

| Primary schools | Primary schools per 10,000 people |
|---|---|
| ![Number of primary schools by county](images/primary_schools_count.png) | ![Primary schools per 10,000 people by county](images/primary_schools_per_10k.png) |

## Problem

Kenya's county school counts are published inside a 154-page PDF, which cannot be mapped or queried. This project extracts them, checks them and turns them into spatial data.

## Results

| Highest per 10,000 people | | Lowest per 10,000 people | |
|---|---|---|---|
| Tharaka Nithi | 13.9 | Nairobi | 1.9 |
| Kitui | 13.4 | Kiambu | 3.8 |
| Baringo | 12.7 | Garissa | 3.8 |
| West Pokot | 11.5 | Mandera | 4.0 |
| Elgeyo Marakwet | 10.6 | Wajir | 4.0 |

Kitui has the most primary schools (1,523). The extracted data is in [`outputs/schools_per_county.csv`](outputs/schools_per_county.csv).

## Data

| Source | Used for | Terms |
|---|---|---|
| Ministry of Education, Republic of Kenya. [*Basic Education Statistical Booklet 2020*](https://www.education.go.ke/sites/default/files/Docs/The%20Basic%20Education%20Statistical%20Booklet%202020%20%281%29.pdf) | Public and private schools by county | The PDF states no licence, so it is linked here and not included. |
| Kenya National Bureau of Statistics (2019). [*2019 Kenya Population and Housing Census, Volume I*](https://www.knbs.or.ke/wp-content/uploads/2023/09/2019-Kenya-population-and-Housing-Census-Volume-1-Population-By-County-And-Sub-County.pdf), Table 2.2 | Population by county | © KNBS 2019. "Extracts may be published if the source is duly acknowledged." |
| [geoBoundaries](https://www.geoboundaries.org/) gbOpen, KEN ADM1. Original source: RCMRD GeoPortal, Africa GeoPortal | County boundaries | Listed by geoBoundaries as Public Domain |

geoBoundaries citation: Runfola, D. et al. (2020). geoBoundaries: A global database of political administrative boundaries. *PLoS ONE* 15(4): e0231866.

## Method

1. Extract the pre-primary, primary and secondary tables from the PDF with pdfplumber.
2. Check them: 47 counties, public + private = total in every row, and county sums equal to the national totals printed in the PDF.
3. Join schools, boundaries and population in DuckDB Spatial, matching county names across the three sources.
4. Calculate primary schools per 10,000 people and map both measures in GeoPandas, using five groups of roughly equal size.

## How to run

Download the [education booklet](https://www.education.go.ke/sites/default/files/Docs/The%20Basic%20Education%20Statistical%20Booklet%202020%20%281%29.pdf) from the Ministry of Education (154 pages) and save it as `data/basic_education_statistical_booklet_2020.pdf`. The extracted table is already in `outputs/`, so you only need the PDF to run the notebook.

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook kenya_schools_gis_pipeline.ipynb
```

Run it from the repository folder. The first run downloads DuckDB's spatial extension, so it needs an internet connection.

## Limitations

- School counts are for 2020 and population is for 2019.
- The rate uses total population, not children of primary school age (6 to 13).
- More schools per person does not mean better access. Schools differ in size, and sparsely populated counties need more, smaller schools. Distance, enrolment and quality are not measured.

## Licence

The code is under the [MIT License](LICENSE). It does not cover third-party data: the education booklet, census figures and county boundaries keep the terms listed under Data.
