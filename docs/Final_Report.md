# How Has Collaboration in Scientific Research Changed Across arXiv Fields Over Time?

## Abstract

This project looks into changes in the nature of scientific collaboration within different fields on arXiv over time. Specifically, are researchers collaborating more across different academic fields? To study this we look at whether scientific research teams have on average grown, and also if researchers are collaborating more across different areas of expertise. We extract title and abstract text, categories, author information as well as document embeddings for our analysis. We then study three sub-questions: Has research on arXiv changed over time in terms of team size? Has average team size changed across fields over the years on arXiv? Are scientists more and more collaborating across fields? We utilize Sentence-BERT (SBERT) embeddings in order to gain more insight into these questions. Our results show that by the year 2025 papers have on average 7.13 authors and a median value of 3. Thus, at least half of the papers in the dataset had 3 authors or fewer. Our author-history analysis also showed that in 2011, 12.62% of comparable papers had at least one pair of authors whose previous research fields did not overlap, and this percentage increased to 16.08% by 2025.

## 1. Introduction

What changes, if any, have there been in the nature of scientific collaboration within different fields represented on arXiv, over the years? We have three sub questions:

1. Within each arXiv field, has average team size changed over time?
2. Has the amount of cross-field research increased over time?
3. Have authors expanded collaboration outside of their main field of expertise?

To answer these we first assess the arXiv database to count authors on various papers. Then we look at papers from different fields and at what previous fields the authors have published in. To help us group papers we use SBERT embeddings to represent various paper topics and analyze them. We see team sizes increased on average in several fields. Whether researchers collaborate more with authors outside of their fields depends on what year and field you consider.

## 2. Background

- The arXiv data includes id of the paper, title, abstract, authors, date of submission and subject categories. Authorship list only names people that contributed to that paper. It does not state the amount of contribution.
- Categories can have a '.' followed by more information on the field. To keep it simple we consider only the field before the first '.' (e.g. cs.AI and cs.LG both map to cs).
- We measure collaboration with the following subquestions:
1. How many authors are listed on the paper? (team size)
2. Is the paper listed in more than one field group? (paper categories)
3. Can you find previous works of at least two authors such that the sets of previous field groups don’t overlap?
- Using SBERT we represented paper abstracts and titles with vectors and obtained cosine similarity scores between the vectors to help indicate similarity of topics.

## 3. Methods

### Data preparation

We used the Cornell University arXiv metadata dataset available on Kaggle. Prior to analysis we cleaned up the data. We first standardized some text fields and got submission dates for each paper from its first version. We also removed records with multiple copies of the same paper ID, records with missing details, and records from 2026 as the analysis focuses on records from 1992-2025.

Due to large dataset, for each unique combination of submission year and primary category we randomly sampled up to 1000 records. We set the random seed to 42 for consistency.

Our sample contained 1,581,003 records ranging from 1986 to 2025, which we restricted prior to analyzing records between 1992 and 2025. Because we took a sample of the larger dataset, the conclusions reached only reflect our sample of the arXiv database.

### Team-Size Analysis

We wanted to assess changes in authors per paper over the years. To do so we separated name entries with ‘and’ and commas. We then computed the average and median author per paper for the years 1996-2010 and 2011-2025 in the 8 most populous fields.

Since average is heavily influenced by outliers, we used both the average and median to represent author counts of typical research teams.

We also looked for a change in team size when researchers worked on similar topics. We intended to randomly choose 1,000 papers across the available fields, with papers from both of the selected periods of time, using the random seed 42.

We calculated vectors representing paper titles and abstracts using the all-MiniLM-L6-v2 model. Longer texts were split and averaged.

To compare papers on similar topics we calculated the cosine similarity of the vectors for each of the older and newer papers within each field. We kept 60% of the pairs with the highest similarity, and rounded down to have at least one pair for each field.

We can compare team size for papers on similar topics this way. It doesn’t tell us why team sizes have changed.

### Category-Based Cross-Field Analysis

We categorized papers by more than one field as being cross-field, to find the number of cross-field papers each year.

To evaluate cross-field patterns in other fields, we set a baseline threshold of 100 papers in a given field, in a given year.

We chose 3,000 papers in total, 500 each from cs, math, physics, astro-ph, hep-ph, and cond-mat.

We represented abstracts and titles of these papers as 384 dimensional vectors using SBERT, normalized the vectors, and reduced them to 50 dimensions using PCA. Lastly we ran HDBSCAN with two different configurations on the 50 dimensional vectors to find similar papers.

Within each of these groups we compared cross-field papers from 1992-2010 and 2011-2025.

### Author-History Analysis

Academic categories may not fully illustrate a researcher’s background. Thus, we checked the prior experience of researchers.

We ordered papers chronologically, and based on each researcher’s previous publications we constructed a ‘research profile’ for them. Profiles were only created after we had processed all papers of a year.

Comparable papers were those where authors had previous research history available in our system. If two authors had previous publications in field groups that did not overlap, they were considered a cross-field pair.

We found the percentage of comparable papers with at least one cross-field pair and the percentage of comparable author pairs classified as cross-field.

An uncertainty in our analysis is the lack of author id’s in the data. To identify different authors we relied on name normalization.

## 4. Results

### Team Sizes Across Fields

On average research team sizes have increased. This is evidenced by the average team size of 7.13 authors per paper in the year 2025 as opposed to the median team size of 3 authors in that year.

On average, during 1996-2010 to 2011-2025, authors increased in all 8 fields.

| Field group | Earlier mean | Recent mean | Change |
| --- | ---: | ---: | ---: |
| Astrophysics | 6.25 | 11.44 | +5.18 |
| Physics | 3.46 | 5.89 | +2.44 |
| Electrical engineering and systems science | 2.22 | 4.36 | +2.14 |
| Computer science | 2.63 | 3.81 | +1.18 |
| Condensed matter | 3.57 | 4.52 | +0.95 |
| Statistics | 2.50 | 3.22 | +0.73 |
| High-energy theory | 2.19 | 2.50 | +0.31 |
| Mathematics | 1.77 | 2.08 | +0.31 |

Note: Changes were calculated before rounding.

The highest change was in astrophysics while minimal change occurred in mathematics and high energy theory. In both periods the median number of authors on an astrophysics paper was 4.

So most likely changes occurred in the size of the very large teams.

As part of our evaluation we looked for similar papers on other topics. Results are preliminary as some of the matching cells have yet to be rerun.

| Field | Matched pairs | Change in mean authors |
| --- | ---: | ---: |
| astro-ph | 16 | +3.81 |
| cond-mat | 16 | +0.81 |
| cs | 16 | +0.94 |
| eess | 13 | +1.46 |
| gr-qc | 16 | +0.69 |
| hep-ex | 16 | +152.44 |
| hep-lat | 16 | +2.94 |
| hep-ph | 16 | +0.69 |
| hep-th | 16 | −0.44 |
| math | 16 | −0.25 |
| math-ph | 15 | 0.00 |
| nlin | 15 | −0.53 |
| nucl-ex | 15 | +33.53 |
| nucl-th | 15 | −1.53 |
| physics | 15 | −5.00 |
| q-bio | 15 | +3.00 |
| q-fin | 15 | +0.73 |
| quant-ph | 15 | +0.60 |
| stat | 15 | +1.47 |

From matching topics we found that not every field showed an increase. Experimental high energy physics and experimental nuclear physics showed some of the largest increases in average team size.

Once again, with very small matched sample size, averages may be impacted by a very small number of papers with very large teams.

### Category-Based Cross-Field Activity

We did not observe a steady increase in cross-field research with time. The proportion of cross-field papers increased from 20.07% in 1992 to 35.81% in 1995. After that the percentage fluctuated up and down.

More recently, the percentage of cross-field research papers declined from 35.27% in 2020 to 31.22% in 2025 (a decline of about 4.05 percentage points). Of course these results apply only to our sampled dataset, and may not generalize to all scientific research.

Using semantic analysis we identified two clusters, the first of which is mostly related to physics research, and the second to research in computer science and mathematics.

The first setting of the HDBSCAN algorithm resulted in 1,848 unassigned papers of the 3,000 total. When we relaxed the algorithm to include some of the noise, the number of unassigned papers decreased to 1,467, while the two clusters remained the same.

| Semantic group | 1992–2010 | 2011–2025 |
| --- | ---: | ---: |
| Computer science–mathematics | 14.3% | 18.0% |
| Physics-related | 15.8% | 22.5% |
| Noise / unassigned | 19.4% | 32.3% |

Between the two time periods analyzed, cross-field research increased in all three clusters. Of the three, the most noticeable increase occurred in the cluster with the unassigned papers.

One possible explanation is that papers covering more than one field are harder to group into a single cluster. However we cannot verify this based on our results.

These results do not conflict with the post-2020 decrease identified in previous analysis as different data and time periods were used in each case.

### Authors' Previous Research Fields

In the last part of our study we checked if collaboration among people of different academic backgrounds increased.

Of the 948,754 multi-author papers in our dataset, 615,189 had authors with comparable research backgrounds.

| Measure | 2011 | 2025 |
| --- | ---: | ---: |
| Comparable papers | 16,239 | 52,130 |
| Papers containing a cross-field pair | 2,049 | 8,385 |
| Percentage of comparable papers | 12.62% | 16.08% |
| Percentage of comparable author pairs | 3.29% | 0.88% |

The share of papers containing cross-field author pairs increased from 12.62% in 2011 to 16.08% in 2025. This is an increase of approximately 3.47 percentage points before rounding.

In the same period, the share of individual author pairs classified as cross-field dropped from 3.29% to 0.88%.

These results seem inconsistent. However they are looking at different factors. Papers only need one cross-field author pair for the paper to be categorized as such. Pair level measures take into account all comparable pairs of authors. With larger teams there are many more possible author pairs, so a paper can contain at least one cross-field pair even when cross-field pairs represent only a small percentage of all comparable pairs.

Our findings show that scientific collaboration is transforming. Research teams have grown, and a larger percentage of comparable papers contain at least one pair of authors with different previous research fields. Having said that, this varies significantly across different research areas, time periods and methods used to study collaboration.

## 5. Discussion

The nature of changes in collaboration on arXiv is complex and changes based on definition. For this study we determined team size, cross field papers, field of study of the paper and field of study of the authors of the paper.

First we analyzed team size. Overall average team size increased for the field categories. There were several outliers. Team size in math and high energy theory did not change as much as team size in astrophysics. As the average and median team size values suggest, many average team sizes are heavily influenced by several very large team sizes. While average team size may have increased overall, many of those increases did not occur uniformly.

Once again we analyzed team size on those papers found using SBERT embeddings to represent different topics of research. Team size increased in some topics but decreased in others. Care should be used in drawing conclusions from team average sizes, as averages in various topics may be heavily impacted by a small number of very large teams in other topics.

Analysis of the different categories did not indicate a uniform increase of any field with any other. Over time, the levels fluctuated. The annual analysis of cross-field activity showed decreases in the most recent years, though when comparing 1992-2010 to 2011-2025 cross-field activity within the semantic groups increased.

Using the SBERT language model and HDBSCAN, we clustered the documents into two semantic groups: physics and computer science & math. Documents not assigned to either of these groups by HDBSCAN were labelled as noise/unassigned. Interestingly, from 1992-2010, the level of cross-field research within these unassigned papers was 19.4%, which increased to 32.3% for the years 2011-2025. One possible explanation is that papers covering several fields may be harder to place into one clear semantic group. Currently we are unable to test this hypothesis.

We found mixed results also in our author history analysis. The share of comparable papers containing at least one pair of authors with previous research in different disciplines increased from 12.62% in 2011 to 16.08% in 2025. However, at the author pair level the share of cross-field pairs decreased from 3.29% to 0.88% during the same time frame. These figures depend on the unit of analysis. Papers with a cross-field pair of authors can have many author pairs that are not cross-field. This is especially important for larger teams. Thus, a paper can contain at least one cross-field author pair even if cross-field pairs make up only a small share of all comparable author pairs.

In general, there are more levels to collaboration now. Team size, category, and content of research papers can be studied, as well as authors’ research history. For a more complete understanding of collaboration we can study all four of these areas.

### Positionality Statement

As students, working with such a large, unstructured dataset like arXiv has led us to make decisions during the analysis that may have biased the outcome of our study. Since we lack deep domain knowledge on the topics covered by papers on arXiv, we had to rely on categories on the site and external text-based models to represent different fields. We fixed our random seeds to enable other users to attempt to reproduce our results. This means other decisions made, like how to separate different fields of study and the sample of papers and parameters used for the clustering algorithm, may have impacted our results.

### Limitations

This work also has several other limitations. As we only sampled research based on year and category, the results cannot be generalized to the entirety of the arXiv repository. In addition, different fields use arXiv differently and more or less intensely. It can also differ over time. This means that representation on arXiv across various scientific domains is also unbalanced.

Author disambiguation is another problem. We normalise name representations of authors in order to group publications by the same author. Of course, this introduces the potential of errors where different people with similar names may be grouped as the same author, or different name forms of the same person may be treated as different authors. Author profiles in the first years of the time frame of our analysis also had less previous publication history available.

The metrics we used to measure multidisciplinary research papers are also not precise. A single paper can belong to different fields on arXiv. A paper being listed in several categories does not necessarily mean that the individual authors themselves come from different research backgrounds.

Because our embedding analysis used a sample of 3,000 papers rather than the full dataset, it was still limited. From our total dataset of 3,000 papers, several remained unassigned even after tuning parameters of the HDBSCAN algorithm. Also our dataset on many fields was too small to draw many conclusions on topics, therefore any findings can only be exploratory in nature.

Lastly we show various patterns and associations within the data; however, we cannot determine causation for these trends. Possible factors contributing to the observed trends include development of more research fields, larger scientific collaborations, changes in publishing patterns and the increase in preprints being uploaded to arXiv.

With more time we would also improve matching authors with their publications, increase sample sizes, use more and different seeds to generate samples, group various fields differently, add confidence intervals, map authors’ previous work and assess changes in an author’s background relative to the size of their team and area of study.

## 6. Conclusions

The metrics used to measure collaboration will ultimately determine the types of trends one sees regarding collaboration of scientific papers uploaded to arXiv.

While the size of research teams did grow in the major fields, it didn’t do so to the same extent. Inter-field category participation was also variable and didn’t follow a single upward trend. Semantically, the SBERT and HDBSCAN results showed physics-related categories grouped together, and computer science and math grouped together as well.

Based on author history of the papers in our dataset, more 2025 papers had at least one author pair with previous papers in different scientific areas than papers from 2011. However, at the individual author-pair level, the percentage classified as cross-field decreased. Thus, depending on how one defines and measures collaboration, different conclusions can be made.

Overall, scientific collaboration is complicated. While we saw research teams get larger, a paper covering several fields does not necessarily mean that its authors come from different research backgrounds. More measurements of collaboration together may better define its true nature and the changing landscapes.

To further develop this project we would like to analyze larger and more even datasets, refine our method of identifying unique authors, try other grouping techniques and define fields differently. Additionally, the analysis would benefit from further assessment of previous publications by each author. All of these may also better define cross field research collaborations.

## Statement on AI Usage

- ChatGPT was used to write code as well as assist with explanations in the analysis.
- AI explained some of the code used in this project in ways that allowed us to better express concepts to people that do not understand coding. Additionally, AI sped up the coding process and helped pinpoint and debug coding errors. AI greatly assisted with this project. Without it, we most likely would not have finished within the timeframe of this semester.
- Some concerns may be with some errors in results as well as the potential for AI to extrapolate beyond its actual findings. To account for this, members of our group double checked results prior to submitting.