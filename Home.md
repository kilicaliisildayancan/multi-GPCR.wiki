Here the scripts and procedures are elaborated upon. I though a wiki would be easier to navigate compared to a very long README file.

# Finding multi-GPCRs

## Searching for GPCRs using seeds

### Seed selection

### Strenghtening seeds (hhblits_seed-on-DB.sh)

* [HHblits search](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/hhblits_seed-on-DB.sh)

### GPCRdb alignments (family_alignment_GPCRdb.py, familyGPCRdb.json)

* [Fetch families from GPCRdb](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/family_alignment_GPCRdb.py)

* [GPCRdb families](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/)

### Profile building (a3m-to-sto.sh, hmmbuild.sh)

* [A3M to STO conversion](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/a3m-to-sto.sh)

* [Profile building from alignments](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/hmmbuild_from_seedALN.sh)

### Searching databases (hmmsearch_profiles-on-DB.sh)

* [HMMER search](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/hmmsearch_profiles-on-DB.sh)

## Applying "loose" filters on results

### Pre-filtering (prefilter.py)

* [Pre-filtering by individual hits](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/filtering/prefilter.py)

### Filtering by length of span (length-filter.py)

* [Filtering by span length](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/filtering/length-filter.py)

## Identifying high-scoring hits

### Hmmpress and hmmscan (hmmpress_from_seedHMM.sh, hmmscan_prsSeed-on-candidates.sh)

* [Building profile database](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/analysis/profileDB/hmmpress_from_seedHMM.sh)

* [Searching candidates against the profile database](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/analysis/profileDB/hmmscan_prsSeed-on-candidates.sh)

### Parsing hits into hit vectors (hits-from-hmmscan.py)

* [Parsing hmmscan output](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/analysis/profileDB/hits-from-hmmscan.py)

## Visualizing the results

### Plotting hits versus sequence indices (multiplePlots-to-PDF.py)

* [Plotting hits to PDF](https://github.com/kilicaliisildayancan/multi-GPCR/blob/main/scripts/plotting/HSPplots/multiplePlots_to_PDF.py)

### Identifying GPCR domains by hit vectors (movingAvg_hitVector.py)

* [Plotting hits to PDF with domain highlights](https://github.com/kilicaliisildayancan/multi-GPCR/blob/main/scripts/plotting/HSPplots/movingAvg_hitVector.py)

# Identifying Classes and functionality

## Counting amount of TM helices from a known HMM profile and HMMSEARCH output

* [GPCRdb families](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/)

* [Counting TMs](https://github.com/kilicaliisildayancan/multi-GPCR/blob/main/scripts/filtering/count_tms_from_hmmout.py)

Condition for helices
with a given $h, k$ (hmmfrom, hmmto respectively) and TM indices:

$$
 \begin{bmatrix}
  start_{1} & end_{1} \\
  \vdots & \vdots \\
  start_{7} & end_{7}
 \end{bmatrix}
$$


Thus to count the helices, we sum over the condition evaluating if helices are inside $h, k$ with a tolerance $tol$ is:

$$
\sum_{n = 1}^{7}((end_{n} - h \gt tol) \cap (k - start_{n} \gt tol))
$$




# Analyzing taxonomical relationships

