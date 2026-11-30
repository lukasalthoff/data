# Representative US Census Links (1850-1950)
This repository contains crosswalks to link census records for men and women in the United States from 1850 to 1950, constructed by combining historical census records with Social Security Number (SSN) application data. The dataset enables tracking individuals across multiple censuses despite name changes (e.g., due to marriage) and is particularly valuable for including women in the study of intergenerational mobility.

NOTE: Some versions of the census use upper-case histid identifiers, others use lower-case identifiers. All of our links use the lower-case version. Please make sure to replace potential upper-case identifiers with lower-case equivalents before merging (e.g., in Stata: "replace histid = lower(histid)").

## Download
The crosswalks are attached to GitHub releases, one release per version. Each release has 45 census pairs, each as CSV and Stata `.dta` (`<year1>_<year2>.csv` / `.dta`, columns `histid_<year1>,histid_<year2>`), plus a `SHA256SUMS.txt` file to check downloads.

| Version | Release | Use it for |
|---|---|---|
| **3.0 (November 2026), current** | [census-links-v3.0](https://github.com/lukasalthoff/data/releases/tag/census-links-v3.0) | New work. About 18% more links than 2.0. |
| 2.0 (February 2025) | [census-links-v2.0](https://github.com/lukasalthoff/data/releases/tag/census-links-v2.0) | Reproducing Althoff, Brookes Gray & Reichardt, "Mothers, Schools, and the Making of American Human Capital Mobility", which uses these links. |

Single files can be fetched by URL, e.g. `https://github.com/lukasalthoff/data/releases/download/census-links-v3.0/1900_1930.csv`.
Until November 2026 the 2.0 files were stored in this folder with Git LFS; they are unchanged in the 2.0 release (same checksums).

See the [version history](#version-history) for what changed.

### Citation
If you use this data, please cite:
Althoff, Lukas, Brookes Gray, Harriet, & Reichardt, Hugo (2024). America’s Rise in Human Capital Mobility. [Working Paper](https://lukasalthoff.github.io/pdf/igm_mothers.pdf)

## Data features (Version 2.0; Version 3.0 has about 18% more links)
- Links 42 million unique individuals across non-adjacent census decades (186 million total linked census records)
- Covers approximately 16-24% of the US population during 1910-1940 and 2-14% during 1850-1900
- Tracks women before and after marriage using SSN application data containing both maiden and married names
- More representative than existing historical linked census datasets, particularly for women and racial minorities

## How the versions compare
We ran the same checks on all three versions. Version 1.0 is the preliminary 2023 set: 36 census pairs from 1850 to 1940, with no links to 1950.

| | Version 1.0 (2023) | Version 2.0 (2025) | Version 3.0 (2026) |
|---|---|---|---|
| Links, all pairs | 114.8M (36 pairs) | 185.6M (45 pairs) | 218.3M (45 pairs) |
| Links, the 36 pairs without 1950 | 114.8M | 122.6M | 151.3M |
| Representativeness gap (lower is better) | 0.148 | 0.152 | 0.146 |
| Literacy error rate (lower is better) | 4.1% | 4.1% | 4.0% |
| Agreement with Census Tree links (higher is better) | 85.1% | 84.9% | 85.7% |

**Linked records.** A record counts as linked if it appears in at least one crosswalk. Version 3.0 links more records in every census year, and most of the gain is among women ([by sex](figures/fig2_coverage_by_sex.png), [by census pair](figures/fig3_links_per_pair.png)).

![Linked records and coverage by census year](figures/fig1_sample_size_by_year.png)

**Representativeness.** For 16 characteristics (sex, race, nativity, marital status, urban and farm residence, age, schooling, labor force, wages and others) we compare linked records with the full census and take the absolute standardized difference. Lower is better. Version 3.0 is closer to the census on sex, labor force participation, wages and schooling, and somewhat further on nativity and urban or farm residence ([by characteristic](figures/fig5_representativeness_by_covariate.png)).

![Representativeness of the linked sample](figures/fig4_representativeness.png)

**Literacy error rate.** The share of links where the person is literate in the earlier census and illiterate in the later one, which should be rare for true links. The 1940 and 1950 censuses do not ask about literacy. For pairs with those years (dotted bars), literate means at least two years of school, and in 1950 only sample-line persons count, since only they were asked about schooling.

![Literacy error rates](figures/fig6_error_rates.png)

**Agreement with Census Tree links.** Among our links whose earlier record also has a Census Tree link, the share where both point to the same later record (pairs 1900 to 1940, pooled).

![Agreement with Census Tree links](figures/fig7_ct_agreement.png)

## Data construction
The dataset was constructed through a multi-stage process:
1. **SSN Application Linking**

   Matched SSN applications to census records using detailed criteria including
   - Full names (applicant's first and middle names and parents' full names)
   - Race
   - Sex
   - Year of birth
   - State of birth
2. **Parent Identification**

   Linked applicants' parents to census records using
   - SSN application parent information
   - Census household relationships
   - Parent birthplaces
   - Spouse names
3. **Cross-Census Linking**

   Connected census records across decades using the established SSN and synthetic identifiers. The final dataset consists of crosswalks between “histids” (unique identifiers of individuals specific to each census decade) across adjacent and non-adjacent census decades.

## Getting started
1. **Download Census Crosswalks**
   - Download the crosswalk files from the [latest release](https://github.com/lukasalthoff/data/releases/tag/census-links-v3.0) (see [Download](#download))
   - Files are organized by census year pairs (e.g., `1850_1860.csv`)
   - Each file contains the pair of linked histids
2. **Obtain Census Data from IPUMS**
   - Go to IPUMS USA website
   - Select census years
   - Add variables of interest (histid identifiers will be included automatically)
3. **Merge Crosswalks with Census Data**

### Code Examples
<details>
<summary>Python</summary>

```python
census1900 = pd.read_csv('census1900.csv')
census1930 = pd.read_csv('census1930.csv')
crosswalk = pd.read_csv('1900_1930.csv')

# Add year suffix to 1900 census variables
census1900.columns = [f"{col}_1900" if col != 'histid' else col for col in census1900.columns]

# Rename histid to match crosswalk
census1900 = census1900.rename(columns={'histid': 'histid1900'})

# Merge 1900 census with crosswalk
merged_data = crosswalk.merge(
    census1900,
    on='histid1900',
    how='left'
)

# Add year suffix to 1930 census variables
census1930.columns = [f"{col}_1930" if col != 'histid' else col for col in census1930.columns]

# Rename histid to match crosswalk
census1930 = census1930.rename(columns={'histid': 'histid1930'})

# Complete the merge with 1930 census
final_data = merged_data.merge(
    census1930,
    on='histid1930',
    how='left'
)

# Example: Study occupational transitions
occupational_mobility = final_data.groupby(['occupation_1900', 'occupation_1930']).size()
```
</details>

<details>
<summary>R</summary>

```r
# Load required libraries
library(dplyr)
library(tidyr)

# Read the data
census1900 <- read.csv('census1900.csv')
census1930 <- read.csv('census1930.csv')
crosswalk <- read.csv('1900_1930.csv')

# Add year suffix to 1900 census variables
names(census1900) <- ifelse(names(census1900) != "histid",
                           paste0(names(census1900), "_1900"),
                           names(census1900))

# Rename histid to match crosswalk
names(census1900)[names(census1900) == "histid"] <- "histid1900"

# Merge 1900 census with crosswalk
merged_data <- left_join(crosswalk, census1900, by = "histid1900")

# Add year suffix to 1930 census variables
names(census1930) <- ifelse(names(census1930) != "histid",
                           paste0(names(census1930), "_1930"),
                           names(census1930))

# Rename histid to match crosswalk
names(census1930)[names(census1930) == "histid"] <- "histid1930"

# Complete the merge with 1930 census
final_data <- left_join(merged_data, census1930, by = "histid1930")

# Example: Study occupational transitions
occupational_mobility <- final_data %>%
  group_by(occupation_1900, occupation_1930) %>%
  summarise(count = n())
```
</details>

<details>
<summary>Stata</summary>

```stata
* Read the data
use "census1900.csv", clear

* Rename all variables except histid to add _1900 suffix
foreach var of varlist * {
    if "`var'" != "histid" {
        rename `var' `var'_1900
    }
}

* Rename histid to match crosswalk
rename histid histid1900

* Save temporary file
tempfile census1900_temp
save `census1900_temp'

* Read and prepare crosswalk
use "1900_1930.csv", clear

* Merge with 1900 census
merge 1:1 histid1900 using `census1900_temp', keep(master match) nogen

* Save temporary merged file
tempfile merged_temp
save `merged_temp'

* Read and prepare 1930 census
use "census1930.csv", clear

* Rename all variables except histid to add _1930 suffix
foreach var of varlist * {
    if "`var'" != "histid" {
        rename `var' `var'_1930
    }
}

* Rename histid to match crosswalk
rename histid histid1930

* Merge with previous data
merge 1:1 histid1930 using `merged_temp', keep(master match) nogen

* Example: Study occupational transitions
tab occupation_1900 occupation_1930
```
</details>


## Version history
### Version 3.0 (November 2026)
Rebuilt links with a revised version of the linking algorithm. The 45 crosswalks hold 218.3 million links, up from 185.6 million in Version 2.0 (+18%). Changes include:
- A faster, rewritten matching cascade for linking SSN applications to census records.
- Parents who are themselves SSN applicants are recognized and linked through their own application, which adds links for fathers and mothers in years without a household link.
- Corrected coding of marital status in the parent search, plus several smaller fixes to name and household matching.

As in Version 2.0, every crosswalk is one-to-one: within each census year a person has one record and a record one person, and each pair joins two years on the person, so a record appears at most once per crosswalk.

### Version 2.0 (February 2025)
Updated links including
- Links to the 1950 census
- Improvements to the linking algorithm

### Version 1.0 (November 2023)
Preliminary set of links shared with individual research teams for validation purposes.
