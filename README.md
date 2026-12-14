# What should we name our baby?


## Team Members

| Name | GitHubID | Role / Focus |
| --- | --- | --- |
| Talha Tariq | mrozoen | Visualization & Joining |
| Rachel Zeng | rzeng866 | EDA & Analysis |
| Sophia Chung | szphzz | Joining & Filtering Data |
| Davey Grimes | Xerion1 | Joining & Filtering Data |
| Korbin White | korbinvwhite | Visualization & Joining |

---

## Problem Statement
Choosing a baby name might be impacted by many things like cultural trends, popular media, and societal preferences.
Name popularity changes over time, and we want to analyze if these trends might be correlated to the names that appear
in books. Do names become more popular after they appear in many books, or do books contain the names that are already
popular in society?

Our project wants to investigate the relationship between baby name popularity in the U.S. and the prevalence of the
names in books. By using the Social Security Administration (SSA) Baby Names dataset with the Google Books N-gram 
dataset, we will explore how name frequencies change over time and find possible relationships between literature and
real-world naming trends.

Using the distributed computing techniques we learned in class, Spark will help process and join the datasets by name
and year to discover patterns. Our analysis will focus on the most popular baby names each year, examining how often 
those names appear in books, and then determine whether changes in book name usage are connected to changes in baby
name popularity. Our analysis is limited to the years 1880 - 2019 since the SSA dataset starts from 1880 and the N-gram dataset contains data until 2019.

### Prerequisites

- Run on the cluster: What_should_we_name_our_baby Cluster 3, Databricks Runtime 18 LTS, single node, n2-standard-4, 16 GB RAM, 4 cores
- GCP service account credentials need to be set as environment variables on the
  cluster
- Install the packages in `requirements.txt` on Databricks workspace

### Notebooks (run consecutively from 1 to 4)

| Order | Notebook | What it does |
|---|---|---|
| 1 | `01_create_name_ngram_rdd.ipynb` | Loads the raw data from GCS, pre-processes it into RDDs, and saves the data to `gs://what-should-we-name-our-baby/processed/name_rdd`. If successfully ran, once time is enough, data is stored to bucket.|
| 2 | `02_eda_harry_potter_names.ipynb` | Finds if Harry Potter character names is more common before, during the book and movie releases, and after. Normalizes each name per 100,000 births, plotted verses time and averages by release period. |
| 3 | `03_eda_popular_names_books.ipynb` | Finds if popular baby names start being used more in books. Finds the year a name first became the annual top 10, compares birth rate and book frequency over the 5 years before and after that year. |
| 4 | `04_top_100_names_by_year.ipynb` | Plot the top 100 baby names per year, number of books that each top 100 name has, whether names that appear in books become more popular as baby names over time. |


## Data Sources

### Sources
| # | Source & Link | What it contains | Schema | Access requirements |
| --- | --- | --- | --- | --- |
| 1 | [Google Books N-gram](https://console.cloud.google.com/bigquery?ws=!1m5!1m4!4m3!1sbigquery-public-data!2sgoogle_books_ngrams_2020!3seng_us_1) | This version of the dataset was generated in February 2020 and contains all of the words in the American English books Google has scanned. The dataset contains about 50 million records and is 68 GB uncompressed, so we used SQL to filter the dataset to names present in our second dataset from 1880, prior to creating the initial RDD. | <ul><li>term (string)</li><li>term_frequency (integer)</li><li>document_frequency (integer)</li><li>tokens (string)</li><li>has_tag (boolean)</li><li>years [year (integer), term_frequency (integer), document_frequency (integer)]</li></ul> | Google Cloud Account |
| 2 | [Social Security Administration Baby Names](https://www.ssa.gov/oact/babynames/names.zip) | For each year from 1880, there is a comma-delimited file called yobYYYY.txt. Names have at least 5 occurrences and come from U.S. births where the individual has a Social Security Number. The dataset contains about 2 million records and is 57 MB. | <ul><li>Name (string)</li><li>Sex (string)</li><li>Number (integer)</li></ul> | No requirements |

## Data Preparation (BigQuery -> GCS)
The N-gram dataset that had about 50M terms was filtered in Bigquery BEFORE the Spark stage.   Nested 'years' field was flattened, the tagged forms were removed, and terms were isolated to SSA baby names from 1880 forward, which reduced 1.45B rows to 20,500,898 then exported to GCS as CSV.  Refer to 'BigQueryFiltering.sql'. *(Developed with AI assistance; see file header.)*


## Repository Structure
```
.
├── BigQueryFiltering.sql # BigQuery: filter/flatten n-grams, export to GCS (data prep)
├── 01_create_name_ngram_rdd.ipynb # Load data from GCS, build the two RDDs, save to GCS
├── 02_eda_harry_potter_names.ipynb # EDA: did Harry Potter character names rise during the releases?
├── 03_eda_popular_names_books.ipynb # EDA: do popular baby names appear more in books?
├── 04_top_100_names_by_year.ipynb # EDA: top 100 baby names per year
├── README.md
└── requirements.txt``` ````