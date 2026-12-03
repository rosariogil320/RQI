# Response Quality Index (RQI): Semantic Annotation

## Overview

This repository provides the R script used for the semantic annotation of Spanish-language customer service responses published on X by telecommunications operators. The script supports a methodology for measuring observable response quality using local large language models (LLMs).

The annotation rubric covers empathy, resolution, personalization, and sentiment, which are the four dimensions used in the Response Quality Index (RQI). Tone, main topic, and perceived urgency are also annotated but are not included in the index.

## Repository contents and scope

- `RQI_Semantic_Annotation.R`: corpus filtering, text preprocessing, Spanish-language annotation prompt, local LLM inference, JSON extraction and normalization, and export of annotation results.
- `LICENSE`: MIT license.
- `README.md`: documentation and execution instructions.

The script covers the semantic annotation stage. It does not include the subsequent statistical analyses, human evaluation, recoding of the 42 zero-valued Llama 3.1 scores, or computation of the RQI. It does not enforce all rubric ranges or categorical constraints; these require additional validation before statistical analysis.

## Software requirements

The manuscript reports the following experimental environment:

- R 4.5.3
- Ollama 0.40.6
- rollama 0.3.1
- Windows 11

Install the required R packages:

```r
install.packages(c("readr", "dplyr", "lubridate", "stringr", "rollama", "jsonlite"))
```

For closer replication, use the reported software versions rather than assuming the latest versions are equivalent.

## Local language models

Install and start Ollama and make the models available locally using the identifiers used in the script:

```bash
ollama pull gemma3
ollama pull llama3.1
ollama pull phi4-mini
```

The annotation protocol uses `temperature = 0`, `top_p = 1`, and `repeat_penalty = 1`. Other inference parameters are left at their defaults. The script sets the R random seed to 17. These settings do not guarantee identical LLM outputs across runs or environments. Model tags alone do not identify immutable model versions.

## Input data

The script expects the following CSV files in the R working directory:

- `posts_movistar.csv`
- `posts_vodafone.csv`
- `posts_orange.csv`
- `posts_digimobil.csv`

Each input must contain at least `text`, `tweet_url`, `view_count`, and `created_at`, with compatible column structures across files. The script assumes that customer-directed responses begin with an @mention and that timestamps follow the format expected by its date parser. Adapt the input preparation if using a different export format.

## Execution

1. Place the input CSV files and the R script in the working directory.
2. Ensure Ollama is running and the selected model is available locally.
3. Run the script in R or RStudio:

```r
source("RQI_Semantic_Annotation.R", encoding = "UTF-8")
```

The supplied script runs Gemma 3 by default and writes the results to `post_gemma3v2.txt` as a tab-separated file. To run the other models, change the `modelo` argument in the final `clasificar_tweet()` call to `"llama3.1"` or `"phi4-mini"` and change the output filename to avoid overwriting previous results. Run the script separately for each model.

The exported file includes input-derived fields and the seven annotation variables. Failed requests or unrecoverable JSON outputs are represented by missing values. Review the outputs for missing values, invalid categories, and out-of-range scores before downstream analysis.

## Data availability and privacy

The original X corpus and analytical dataset are not distributed with this repository. Original posts may contain potentially identifying information, and redistribution requires consideration of applicable privacy, rights, and platform requirements. Users must obtain their own appropriately authorized input data. The exported results may retain original post URLs and recipient identifiers and should not be publicly shared without appropriate review.

The shared code enables reuse of the annotation procedure with compatible data but does not, by itself, enable exact reproduction of all published numerical results.

## License

The source code is distributed under the MIT license. See the accompanying `LICENSE` file for details. This license does not grant rights to third-party data or model weights, which are subject to their respective terms.
