Here the scripts and procedures are elaborated upon. I though a wiki would be easier to navigate compared to a very long README file.

# Finding multi-GPCRs

## Searching for GPCRs using seeds

### Seed selection

### Strenghtening seeds (hhblits_seed-on-DB.sh)

### Profile building (a3m-to-sto.sh, hmmbuild.sh)

### Searching databases (hmmsearch_profiles-on-DB.sh)

## Applying "loose" filters on results

### Pre-filtering (prefilter.py)

### Filtering by length of span (length-filter.py)

## Identifying high-scoring hits

### Hmmpress and hmmscan (hmmpress.sh, hmmscan_prstSeed-on-subDB.sh)

### Parsing hits into hit vectors (hits-from-hmmscan.py)


## Visualizing the results

### Plotting hits versus sequence indices (multiplePlots-to-PDF.py)

### Identifying GPCR domains by hit vectors (movingAvg_hitVector.py)

# Identifying Classes and functionality

# Analyzing taxonomical relationships

