# MSBA 305 — F1 2023 Analytics Pipeline

**Course:** MSBA 305 — Data Processing Frameworks  
**University:** American University of Beirut  
**Team:** Aya Masri, Carmen Fhaily, Amira Merheb, Karim Chaar, Laure Awar  

## Domain
Formula 1 Sports Analytics — 2023 World Championship Season

## Data Sources
| Source | Format | Description |
|---|---|---|
| F1 2023 Race Results | CSV | Race positions, points, lap times for all 22 GPs |
| Jolpica F1 API | JSON | Race dates, circuit IDs, driver details |
| F1 Circuit Metadata | XML | Circuit names, countries, GPS coordinates |

## Pipeline Stages
1. Ingestion — pandas (CSV), requests (JSON), xml.etree (XML)
2. Cleaning — null handling, name normalization, circuit mapping
3. Joining — master table (440 rows × 24 columns)
4. SQL Queries — 5 analytical queries via SQLite
5. Visualization — 6 charts via matplotlib

## Key Findings
- Verstappen won 530 points and 19 of 22 races
- Pole position yields average finish of 1.62
- Red Bull had lowest DNF rate (4.5%) vs Williams (18.2%)
- Brazil and Suzuka had highest race attrition
