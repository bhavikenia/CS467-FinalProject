# Metaphors and melodies
**Team JB: Jade Hao & Bhavi Kenia | NLP Project**

**About**

This project looks at whether wordplay and metaphor in song lyrics differ across genres and whether lyric style helps predict song popularity. Popularity is measured by Genius lyric-page views, which is a proxy for popularity, not streams.

**Data**

[5 Million Song Lyrics (Kaggle)](https://www.kaggle.com/datasets/nikhilnayak123/5-million-song-lyrics-dataset/code) 

**NOTE**
- There are two notebooks since the data was big as well as both notebooks in Final Submission folder we used for our final presentation

**Final Presentation Slide Deck**
- [Slide Deck used for Class](https://github.com/bhavikenia/CS467-FinalProject/blob/main/NLP%20Final%20Project.pdf) 

## Description
We ask two questions on one dataset of song lyrics:

1. **Figurative language by genre:** how do rap, pop, and country use metaphor and wordplay when they write about the same themes (love/relationships vs struggle/identity)?
2. **Popularity:** can linguistic features of lyrics predict a song's popularity, measured on artists the model has never seen?

## Related work: what lyrics tell us
| Topic | Work | Finding |
|---|---|---|
| Genre from lyrics | Mayer et al. (2008) | Classify genre using rhyme, part-of-speech, and text-statistic features, with and without bag-of-words |
| Hits from lyrics | Dhanaraj & Logan (2005) | Lyrics slightly outperform beats in predicting hits |
| Hits from lyrics | Singhi & Brown (2014) | 31 rhyme, syllable, and meter features distinguish hits from flops |
| Rhyme in rap | Hirjee & Brown (2010) | A probabilistic rhyme detector shows rhyme features characterize different rappers and genres |

## Dataset
[5 Million Song Lyrics (Kaggle)](https://www.kaggle.com/datasets/nikhilnayak123/5-million-song-lyrics-dataset). We chose it because it has:
- a large sample size, large enough for a balanced genre x theme sample
- genre tags for rap, pop, and country
- views as a popularity measure
- artist and year, for baselines and artist-level splits
- one source for both experiments

### Exploring the data
From 5.9 million rows to 122,350 songs:

| Step | Songs |
|---|---|
| Rap, pop, and country, 1990-2022 | 4.34M |
| Sampled: 5% of rap and pop, 25% of country | 233,687 |
| Confirmed English | 130,640 |
| Cleaned, deduplicated, aggregator pages removed | 122,350 |

Final counts: pop 59,071, rap 47,117, country 16,162. Median log views are highest for country (5.09), then pop (4.64) and rap (4.25). Rap and pop climb after 2012.

Popularity is Genius page views, a proxy and not streams. Country is oversampled, so genre shares are not natural.

**The pop-2015 spike is in the raw data.** Before any sampling or filtering, 351,584 pop songs are tagged 2015, 4.7x the neighboring years. 101 of 136 songs by classic artists (Sinatra, Armstrong, Crosby, ...) are labeled 2015, so `year` is unreliable for some songs. The lyric-feature gain in R² is 0.072 without the 9,339 suspect songs and 0.071 with them, so the result does not depend on them.

## Features
Nine lyric features in six families:

| Family | Features |
|---|---|
| Lexical | MATTR (moving-average type-token ratio), average word length |
| Structure | Repeated-line ratio, average words per line |
| Length | Words per song |
| Rhyme | Rhyme density (CMU Pronouncing Dictionary, any pronunciation) |
| Person | First-person rate, second-person rate |
| Sentiment | VADER compound score |

**Why MATTR:** its correlation with song length is +0.09, against -0.36 for plain TTR.

**How genres differ:**
- Words per song: 425 vs 240 (Cliff's delta 0.62, large)
- Words per line: 10.3 vs 7.5 (delta 0.40, medium vs pop)
- Mean VADER sentiment: -0.15 for rap vs 0.45 for country (delta 0.38, medium)

## Algorithms
**Finding metaphors** (five steps):
1. **Clean:** strip section tags, "Embed", and duplicates; keep songs of 80-1,200 words.
2. **Label theme:** keyword lists for love vs struggle; a song needs 1.5 hits per 100 words and a 1.5x lead over the other theme.
3. **Sample:** 20 songs per genre x theme cell, one per artist: 120 songs, 24 double-annotated.
4. **Annotate:** every line gets a 0/1 label for metaphor and for wordplay (4,726 lines).
5. **Score:** run each detector on the same lines and compare with the human labels.

**Methods:**

| Features | Metaphor and wordplay | Popularity model |
|---|---|---|
| MATTR: unique words in a sliding 50-word window, averaged | Template baseline: "X is a Y", similes, homophones | Gradient boosting on log(1 + views) |
| Rhyme: line-end sounds matched in the CMU dictionary (previous 4 lines) | LLM detector, prompted with our annotation guide | Artist-grouped 5-fold cross-validation |
| Sentiment: VADER, from -1 to +1 | Scored against human labels (precision, recall, F1) | Bootstrap over artists for confidence intervals |

## Results
### Lyric features add about 7 points of R²
Gradient boosting, full dataset (122,350 songs), artist-grouped 5-fold cross-validation:

| Model | Cross-validated R² |
|---|---|
| Genre + year | 0.108 |
| + word count | 0.148 |
| + all 9 features | 0.180 |
| + features, no word count | 0.165 |

- Gain over genre + year: **+0.071**, 95% CI [0.067, 0.075]
- Gain beyond word count alone: **+0.031**, 95% CI [0.029, 0.034]
- Spearman rank correlation: 0.34 to 0.42, baseline to full model

### Comparing models
On a random 60,000-song subset, same cross-validation:

| Model | R² |
|---|---|
| Mean predictor | 0.000 |
| Ridge: genre + year | 0.028 |
| Ridge: + features | 0.086 |
| TF-IDF ridge (words only) | 0.138 |
| TF-IDF + features ridge | 0.168 |
| Boosting: + features | 0.178 |

Ridge on the same nine features reaches 0.086 while boosting reaches 0.178, so nonlinearity matters. Words alone reach 0.138, so topic and vocabulary carry signal too.

### Structure and length carry the signal
R² lost when a feature family is removed: structure 0.0172, length 0.0144, rhyme 0.0040, lexical 0.0032, sentiment 0.0009. Person rates lost -0.0002, i.e. nothing.

Top permutation importances: year (0.2157), n_words (0.0720), avg_line_words (0.0369), g_hip-hop/rap (0.0188), mattr (0.0101), rhyme_density (0.0091), rep_line_ratio (0.0065), g_country (0.0053).

### Where the model fails
| Under-predicted | Views | Predicted |
|---|---|---|
| The Box (Roddy Ricch) | 3,260,164 | 144 |
| This Is America (Childish Gambino) | 5,269,925 | 272 |
| Look At Me (XXXTentacion) | 5,988,808 | 324 |

The most over-predicted songs each have 1 view but were predicted at 926-1,590. Mean absolute error on the log scale: pop 1.43, country 1.58, rap 1.59.

### Metaphor by genre and theme
Template-flagged metaphors per 1,000 words:

| Genre | Love / relationships | Struggle / identity |
|---|---|---|
| Country | 4.6 | 4.7 |
| Hip-hop/rap | 3.7 | 3.2 |
| Pop | 2.2 | 2.2 |

The genre difference is p = 0.049 (n = 120 songs, epsilon-squared = 0.051). Adding the template metaphor and wordplay rates as popularity features changes R² from 0.180 to 0.179.

## Takeaways
- Genres differ clearly in length, line size, and sentiment.
- Lyric features add about 0.07 R² on unseen artists, with tight intervals.
- Structure and length carry most of it; sentiment and person rates add almost nothing.
- The result holds without pop-2015 and on a cohort-relative target.

## Limits and next steps
**Limits**
- The dataset is huge (9.21 GB).
- Rap uses different spellings (e.g. "finna" = about to, "lemme" = let me).
- Country is oversampled, and year is unreliable for some songs.

**Next steps**
- Improve lyric preprocessing to handle slang, abbreviations, and genre-specific vocabulary.
- Balance genre representation to reduce sampling bias when comparing genres.
- Test whether models perform consistently across genres and years.

## Running the code
Everything is in one notebook, `TeamJB_lyrics_pipeline.ipynb`. Sections 1-3 build the data, 4-6 the theme labels and annotation, 7 the features, 8 the popularity model, 9 the metaphor and wordplay detectors, and 10 the combined experiment.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook TeamJB_lyrics_pipeline.ipynb
```
Run the cells top to bottom. The first run downloads the dataset; to use a local copy, set `LYRICS_CSV=/path/to/file.csv` first. All settings are in the Section 0 configuration cells, and slow steps are cached in `data/`.

Three steps need people, not code: the language-filter check (Section 1), the theme-label check (Section 4), and the line-by-line annotation (Sections 5-6). The notebook never overwrites a sheet that already exists, and cells that depend on them skip with a message until they are filled in. The LLM detector runs only if `ANTHROPIC_API_KEY` is set; lyrics are sent to the API when it does.

**Privacy:** `data/` contains lyrics and is git-ignored, as is `kaggle.json`. Results tables and the annotation guide are written to `shareable/`, which has no lyrics and is safe to commit.

## References
1. Mayer, R., Neumayer, R., & Rauber, A. (2008). Rhyme and style features for musical genre classification by song lyrics. *ISMIR 2008*, 337-342.
2. Dhanaraj, R., & Logan, B. (2005). Automatic prediction of hit songs. *ISMIR 2005*.
3. Singhi, A., & Brown, D. (2014). Can song lyrics predict hits? *CMMR 2015*.
4. Hirjee, H., & Brown, D. (2010). Using automated rhyme detection to characterize rhyming style in rap music. *Empirical Musicology Review, 5*(4), 121-145. https://doi.org/10.18061/1811/48548


