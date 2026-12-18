# Telegraph Miners by George Agbe

Declarative Telegraph Protocol miner YAMLs wrapping free, no-key public APIs,
each with a rich endpoint description, typed params and an `intent_mapping`
so answers are read by exact path. Registered on Ethereum Sepolia testnet
for Telegraph Part 2 (Dec 2026). Testnet only.

| Slug | Intents | Upstream |
|---|---|---|
| agbe-fx-ecb | FX_NOW_EUR, FX_NOW_CAD, FX_NOW_SEK | Frankfurter (ECB reference) |
| agbe-fx-convert | CURRENCY_EXCHANGE_CONVERT | Frankfurter (amount conversion) |
| agbe-weather-openmeteo | WEATHER_CHECK_TEMPERATURE, WEATHER_FORECAST_GENERAL | Open-Meteo |
| agbe-crypto-coinbase | CRYPTO_PRICE_USD | Coinbase exchange rates |
| agbe-stock-cnbc | STOCK_PRICE_US_EQUITY | CNBC quote |
| agbe-cve-nvd | CVE_LOOKUP_CVSS, VULNERABILITY_TRIAGE_GENERAL | NVD (NIST) |
| agbe-dns-google | DNS_RECORD_LOOKUP_GENERAL, EMAIL_SECURITY_GENERAL | Google Public DNS |
| agbe-clinicaltrials | RESEARCH_QUERY_GENERAL | ClinicalTrials.gov |
| agbe-token-honeypot | FRAUD_DETECTION_GENERAL | Honeypot.is |
| agbe-europepmc | ACADEMIC_SEARCH_GENERAL | Europe PMC |
| agbe-token-goplus | TOKEN_HOLDER_COUNT_GENERAL | GoPlus token security |
| agbe-sec-edgar | REGULATORY_FILING_MONITOR_GENERAL | SEC EDGAR full-text |

YAML files live in `yamls/`. Registration pins each file by raw URL at a
commit SHA plus the SHA-256 of its raw bytes.
