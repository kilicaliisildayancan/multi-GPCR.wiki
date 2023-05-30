Here the scripts and procedures are elaborated upon. I though a wiki would be easier to navigate compared to a very long README file.

# Finding multi-GPCRs

## Searching for GPCRs using seeds

In this project, protein databases are searched with HMMER, a Hidden-Markovnikov Model-based search tool that takes in a multiple sequence alignment (MSA) and converts it into a HMM profile of state change probabilities. Specifically, we are focusing on primarily GPCRs with already solved structures, but there is some leeway in here that has exceptions. Moreover, the goal of the search is to find proteins with multiple (and full, meaning 7 TMs in each) GPCR domains. This last detail has been not so trivial, as some detected protein sequences have partial GPCR domains that might prove to be interesting.

### Seed selection

Because HMMER will find protein sequences that match the profile well, the seed selection is one of the crucial steps in the project. Initially, ECOD (evolutionarily conserved domains) GPCR sequences were used, representing most, if not all, conserved GPCR sequences. This has produced concrete results in identifying proteins with multiple full GPCR domains. Because the ECOD sequences are only the 7TM region of known GPCRs, a full match in the HMMER output result (full match being the length of the profile with a percent tolerance, e.g. ~70-100%) will correspond to a full GPCR domain in the target sequence.

Additionally, other seeds were used, mainly from GPCRdb, with the rationale that the seeds are already annotated (i.e. while ECOD being ambigious in the functionality, GPCRdb has clear distinction between class A and class B GPCRs), and consequently target proteins can be more easily classified. GPCRdb also has API functionality to only take the 7TM domain. This way full+ GPCR domains (with N- and C-termini) and only 7TM part can be switched back and forth to see the differences in the results. Interestingly, class C receptors have "softer" hits, which were discarded in the search with ECOD seeds (distinct 5 ECOD seeds were matching to a single domain region, and it was not obvious that these were coming from class C GPCRs). With the GPCRdb annotated seeds, these proteins were identified in the search with GPCRdb.

### Strenghtening seeds (hhblits_seed-on-DB.sh)

* [HHblits search](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/hhblits_seed-on-DB.sh)


Because single sequences can't produce MSAs, or more fundamentally contain state change probabilities for HMM profiles/models, seeds are strenghtened using HHblits, which is a profile database searching tool. UniRef30 has profiles of sequences at 30% identity, which is used to create a multiple sequence alignment. With HHblits applied on the initial seed sequences, the search pipeline is started.


### GPCRdb alignments (family_alignment_GPCRdb.py, familyGPCRdb.json)

* [Fetch families from GPCRdb](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/family_alignment_GPCRdb.py)

* [GPCRdb families](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/)

This part is specific to GPCRdb seed searches. To separate the families (lower than classes, but general enough to have a handful of sequences in each family, e.g. CCR4 is under chemokine receptors family), GPCRdb API is called and these families are retrieved as a MSA format, so with GPCRdb seeds, the seed strenthening with HHblits is skipped.

### Profile building (a3m-to-sto.sh, hmmbuild.sh)

* [A3M to STO conversion](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/a3m-to-sto.sh)

* [Profile building from alignments](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/hmmbuild_from_seedALN.sh)

Here, based on HMMER technical IO aspects, MSAs are converted to A3M format, and converted into a HMM profile to be searched against a protein sequence database.


### Searching databases (hmmsearch_profiles-on-DB.sh)

* [HMMER search](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/search/hmmsearch_profiles-on-DB.sh)

Database choice is also important in the search step. Swiss-prot is the most annotated (and trustworthy) database, but seems to lack any multi-GPCR proteins (which is not surprising, due to simple circular reasoning). UniRef100 is the most comprehensive, but searching it is much dirtier and slower compared to UniRef90. For the most part of the search, UniRef90 is used, assuming that it is already representative of UniRef100. HMMER is executed with default parameters against one of these two databases (UniRef90 or 100), and the results are kept to be parsed.


## Applying "loose" filters on results

### Pre-filtering (prefilter.py)

* [Pre-filtering by individual hits](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/filtering/prefilter.py)

Here, any target protein that didn't match more than one time is discarded, as we are expecting to find multiple domains that are 7TMs. Thus, the condition for each target protein in the filter is to have 2+ domain hits. This produces more reliable results when the seed is made up of only 7TM sequences, because when N-/C-termini are included, an insertion/disruption between 7TM domain and them can "fake" 2+ independent domain hits.

### Filtering by length of span (length-filter.py)

* [Filtering by span length](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/filtering/length-filter.py)

Looking primarily at full 7TM domains in the target protein sequences, any hit less than 550 residues (this would be two 7TM domains right after each other packed tightly) is removed. The span length between the first index of the first domain and the last index of the last domain is taken. Although there might be proteins that are missed, 550 total length is short enough that this is a "loose" filter, and more sequences are kept rather than thrown out.

## Identifying high-scoring hits

### Hmmpress and hmmscan (hmmpress_from_seedHMM.sh, hmmscan_prsSeed-on-candidates.sh)

* [Building profile database](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/analysis/profileDB/hmmpress_from_seedHMM.sh)

* [Searching candidates against the profile database](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/analysis/profileDB/hmmscan_prsSeed-on-candidates.sh)

When target sequences are collected from the filters, they are put in a separate multi-GPCR candidate protein sequence "database". All the seed profiles are concatenated together (using hmmpress) and searched against this database. This way, it is visible which seeds recurrently hit the same domain piece. This method gives more confidence in the fact that these are in fact 7TM domains, and multiple of them exist in the same target protein. Hmmscan from HMMER package is used to make use of the hmmpressed seed profiles. 

Importantly, AlphaFold2 predictions are done for the final constesters, since this is a much more reliable method of confidently saying this hypothetical protein sequence, if expressed and transported, does in fact have multiple GPCR domains. 7TM helix prediction is much better with AF2, and this allows a final manual filter for full GPCR domains. There have been occurences that some domains lack a single TM helix, and this was not apparent in the analyses from this method.

### Parsing hits into hit vectors (hits-from-hmmscan.py)

* [Parsing hmmscan output](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/analysis/profileDB/hits-from-hmmscan.py)


## Visualizing the results

### Plotting hits versus sequence indices (multiplePlots-to-PDF.py)

* [Plotting hits to PDF](https://github.com/kilicaliisildayancan/multi-GPCR/blob/main/scripts/plotting/HSPplots/multiplePlots_to_PDF.py)

With seeds from GPCRdb and the match information from the HMMER output, the round-about region of the GPCR domain can be predicted. This is to visualize the domains in the hit-plot that was used to demonstrate the results from hmmscan. The hit plots are made according to this: Given the x-axis for the residue index for the target protein, for each match region in the target protein, the index is elevated one point. In the end, some regions are elevated as high as 40 hits, which means that the corresponding index has 40 different seed profiles matching to that region. To elaborate on the class C example given above, class C-like multi-GPCRs have at most 5 hits from different seeds. This is most likely due to the relative representation of class C GPCRs in life compared to 40-ish hits for class A-like multi-GPCRs. 

### Identifying GPCR domains by hit vectors (movingAvg_hitVector.py)

* [Plotting hits to PDF with domain highlights](https://github.com/kilicaliisildayancan/multi-GPCR/blob/main/scripts/plotting/HSPplots/movingAvg_hitVector.py)

# Identifying Classes and functionality

## Counting amount of TM helices from a known HMM profile and HMMSEARCH output

* [GPCRdb families](https://github.com/kilicaliisildayancan/multi-GPCR/tree/main/scripts/)

* [Counting TMs](https://github.com/kilicaliisildayancan/multi-GPCR/blob/main/scripts/filtering/count_tms_from_hmmout.py)

With the data taken from GPCRdb, whereabouts of helices in the family MSA is possible. The consensus sequence is used for each family, and the formulas below are used to count the amount of helices in a given GPCRdb seed search.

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

## Plotting the taxonomy of each family with the amount of helices as heatmaps

As mentioned before, the helix counting, or the full-domain predictions are not the most reliable method (contrasting to AF2 predictions). This is why any GPCR with more than 7 helices are taken, up to sometimes 40+ helices. With the taxonomy used from the protein identifiers, the whole range of taxonomy (y-axis) is plotted against different clusters of sequences, clustered at 40% identity.


# Analyzing taxonomical relationships

