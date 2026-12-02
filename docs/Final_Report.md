# How Has Collaboration in Scientific Research Changed Across arXiv Fields Over Time?

## Abstract

This project investigates how scientific collaboration has changed across arXiv fields over time. Are researchers collaborating with people from different research areas more than they used to? We will look at whether research teams are becoming larger and whether researchers are increasingly working with people from different research areas. Using author information, paper categories, titles, abstracts, and document embeddings. We look at three sub questions: How has collaboration in scientific research changed across arXiv fields over time? Has the average size of research teams changed over time across different arXiv fields? Are researchers increasingly collaborating with authors whose research interests are different from their own? We use Sentence-BERT (SBERT) text embeddings to help answer those questions. The results show that in 2025, papers have the average(mean) of 7.13 authors and the median of 3, which means at least half of the papers had 3 authors or fewer. Among papers with similar backgrounds authors, in 2011, 12.62% had at least two authors who had previously worked in different fields with no overlap and it went up to 16.08% by 2025.

## 1. Introduction


Our main question is How has collaboration in scientific research changed across arXiv fields over time? With three subquestions:
1. Has the average size of research teams changed over time across different arXiv fields?
2. Has the amount of cross-field research increased over time?
3. Are researchers increasingly collaborating with authors whose previous research fields differ from their own?

These questions help us understand how researchers work together and work across fields. We want to know if research teams are getting bigger and if more researchers from different fields are working together by using the arXiv dataset to count authors for each paper, find papers listed in more than one field, and see which fields authors worked in before. We then use SBERT to compare and group papers by topic. On average, teams got bigger in several fields. Whether work across fields became more common depends on what we count and which years we compare.

## 2. Background

- The arXiv dataset we use includes the paper’s ID, title, abstract, authors, submission date, and subject categories. The author list tells us who worked on a paper, but it does not show how much each person contributed.
- We group categories by the text before a dot ex: cs.AI and cs.LG to just cs. Otherwise, they stay the same.
- We measure collaboration with the following subquestions:
1. How many authors are listed on the paper? (team size)
2. Is the paper listed in more than one field group? (paper categories)
3. Does the paper have at least two authors whose earlier papers we can find and whose past field groups have no overlap? (past work.)
- We use SBERT to convert text into numerical vectors (embeddings) then combine a paper’s title and abstract to represent its content, then find cosine similarity scores. The higher similarity,the more similar the topics.

## 3. Methods

### Data preparation

For this project, we used the Cornell University arXiv metadata dataset available on Kaggle. Before starting our analysis, we cleaned the data by standardizing text, extracting submission dates from the first version of each paper when available, removing duplicate paper IDs, and excluding records with missing information. We also removed records from 2026, as our main analysis focuses on 1992-2025.
Since the original dataset was very large, we kept a maximum of 1,000 papers for each combination of submission year and primary category. We used a random seed of 42 to make our results reproducible.
After cleaning, the dataset contained 1,581,003 records from 1986 to 2025, before applying our main date restriction. Because we used a sampled dataset, our findings represent the selected papers rather than the entire arXiv database.

### Team-Size Analysis

Our goal was to understand how the number of authors per paper has changed over time. We estimated author counts by separating names using commas and the word "and." We calculated the yearly mean and median and compared the eight largest research fields between 1996-2010 and 2011-2025.
We used both measures because papers with very large teams can strongly influence the mean, while the median gives a better idea of a typical research team.
We also wanted to know whether team sizes increased when researchers worked on similar topics. For this analysis,we aimed to select 1,000 papers across all available fields, with equal numbers from both periods within each field, using random seed 42.
We used all-MiniLM-L6-v2 to convert titles and abstracts into numerical vectors. Longer texts were divided into smaller sections, and their vectors were averaged and normalized.

Within each field, we matched earlier and recent papers using cosine similarity, maximizing the total similarity without matching any paper twice. We kept the 60% most similar pairs, rounding down and retaining at least one pair for smaller groups.
This method allowed us to compare papers with similar content, although it does not prove that time itself caused changes in team size.

### Category-Based Cross-Field Analysis

To understand how often research involved different scientific fields, we examined all categories assigned to each paper. A paper was considered cross-field if it belonged to more than one distinct field group.
We calculated yearly cross-field percentages and examined trends across fields. We excluded field-year groups with fewer than 100 papers from our filtered comparison.

We also selected 3,000 papers, with 500 from each of six fields: cs, math, physics, astro-ph, hep-ph, and cond-mat.
Using SBERT, we converted titles and abstracts into 384-dimensional vectors, normalized them, and reduced them to 50 dimensions using PCA. We then applied HDBSCAN with two different configurations to group papers with similar content.
Finally, we compared cross-field percentages within these groups between 1992-2010 and 2011-2025.

### Author-History Analysis

Paper categories do not always tell us whether researchers come from different academic backgrounds. Because of this, we also examined authors' previous research experience.
We processed papers in chronological order and created research profiles based on the fields in which each author had previously published. Profiles were updated only after all papers from the current year had been processed.

Two authors were considered comparable if both had known research histories. If their previous fields did not overlap, we classified them as a cross-field pair.
We calculated the percentage of comparable papers containing at least one cross-field pair and the percentage of comparable author pairs classified as cross-field.
One limitation is that authors were identified using normalized names rather than unique IDs, which could lead to identification errors.


## 4. Results

### Team Sizes Across Fields

Our results show that research teams have generally become larger over time. In 2025, the average number of authors per paper was 7.13, while the median was three. This difference suggests that papers with very large teams strongly influence the average.
All eight major research fields experienced an increase in their average number of authors between 1996-2010 and 2011-2025.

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

Astrophysics experienced the largest increase, while mathematics and high-energy theory showed the smallest changes. Interestingly, the median in astrophysics remained at four authors in both periods.
This suggests that the increase was mainly influenced by changes outside the typical team size.
We also compared papers with similar research topics. The following table presents preliminary results that still need to be confirmed by rerunning the matching cells.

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


Unlike the first comparison, not every field showed an increase after topic matching. Experimental high-energy physics and experimental nuclear physics experienced the largest increases.
However, these results should be interpreted carefully because the matched samples were small, and a few papers with extremely large teams could strongly affect the averages.

### Category-Based Cross-Field Activity

Our results show that cross-field activity did not increase consistently over time. The percentage of cross-field papers increased from 220.07% in 1992 to 35.81% in 1995 and continued to fluctuate afterward.
More recently, it decreased from 35.27% in 2020 to 31.22% in 2025, a decline of approximately 4.05 percentage points. These findings represent our sampled dataset rather than all scientific research.

Our semantic analysis identified two main clusters: one dominated by physics and another by computer science and mathematics.
The initial HDBSCAN configuration left 1,848 of the 3,000 papers unassigned. After using a less restrictive configuration, this number decreased to 1,467, while the two main clusters remained.

| Semantic group | 1992–2010 | 2011–2025 |
| --- | ---: | ---: |
| Computer science–mathematics | 14.3% | 18.0% |
| Physics-related | 15.8% | 22.5% |
| Noise / unassigned | 19.4% | 32.3% |

All three groups showed an increase in cross-field activity between the two periods. The largest increase occurred among unassigned papers.
One possible explanation is that papers covering multiple fields are more difficult to place into a single cluster. However, our results do not confirm this explanation.
These findings do not contradict the decline obsğrved after 2020 because the analyses use different samples and time periods.

### Authors' Previous Research Fields

For the final part of our analysis, we examined whether researchers from different academic backgrounds were increasingly working together.

We analyzed 948,754 multi-author papers, of which 615,189 contained at least one pair of authors with comparable research histories.

| Measure | 2011 | 2025 |
| --- | ---: | ---: |
| Comparable papers | 16,239 | 52,130 |
| Papers containing a cross-field pair | 2,049 | 8,385 |
| Percentage of comparable papers | 12.62% | 16.08% |
| Percentage of comparable author pairs | 3.29% | 0.88% |

The percentage of papers containing at least one cross-field pair increased from 12.62% in 2011 to 16.08% in 2025, an increase of approximately 3.47 percentage points before rounding.
However, the percentage of individual cross-field author pairs decreased from 3.29% to 0.88%, with fluctuations between these years.
Although these results may seem contradictory, they measure different things. A paper only needs one cross-field pair to qualify, while the pair-level measure considers every comparable pair. Larger research teams can therefore strongly influence the second measure.
Overall, our findings suggest that scientific collaboration has changed over time. Research teams have generally become larger, and more comparable papers involve researchers from different backgrounds. However, these changes depend on the research field, time period, and method used to measure collaboration.



## 5. Discussion

Our results show that changes in collaboration on arXiv are complex, and the results vary depending on how collaboration is defined. For this project we focused on the following measures of collaboration: average team size, cross-field papers, paper topics, and the background of the authors.

First we analyzed team size. In general, average team size increased across the major categories. However, team size in some fields, such as astrophysics, changed much more than in other fields such as math and high-energy theory. As illustrated by the difference between average and median team size, the average is heavily influenced by a few extremely large teams. Therefore, although average team size has increased, the amount of increase was not the same across all categories or papers.

After finding similar papers using SBERT embeddings, we again looked at team size. Some topics showed an increase in team size, while others did not. This suggests that changes in team size may partly depend on the type of research being published. However, care should be taken with this interpretation because team-size averages may have been strongly influenced by only a few very large teams in some fields.

The second part, the category-based cross-field analysis, did not show a clear overall upward trend. Instead, the level of cross-field activity fluctuated over time. For example, the yearly analysis showed a decrease in the most recent years, but in the broader comparison between 1992–2010 and 2011–2025, cross-field activity increased. These different results can be explained by the use of different time windows and samples.

We performed an embedding analysis on the texts using SBERT and HDBSCAN and found that papers clustered mainly into two semantic areas: one mostly related to physics and another mostly related to mathematics and computer science. Papers that fell between these areas and could not be confidently assigned to either cluster were labeled as unassigned or noise by HDBSCAN. Interestingly, cross-field activity among unassigned papers increased from 19.4% to 32.3% from 1992–2010 to 2011–2025. It could be that papers covering several research areas are more difficult to place into one clear semantic cluster. Our current analysis, however, does not allow us to confirm this explanation.

Third, mixed results were also found in the author-history analysis. The share of comparable papers containing at least one pair of authors with previous research in different areas increased from 12.62% in 2011 to 16.08% in 2025. In comparison, the proportion of comparable author pairs classified as cross-field decreased from 3.29% to 0.88% during the same period. While a paper is classified as cross-field if it contains at least one pair of authors with different previous field histories, the pair-level measure considers all possible comparable author pairs on the paper. Larger teams create many more possible author pairs, so a paper can contain at least one cross-field pair even while cross-field pairs make up a relatively small percentage of all pairs.

In general, collaboration is becoming more complex. Team size, paper categories, semantic content, and author history each provide only part of the picture. Therefore, looking at all four measures together gives us a more complete understanding of how collaboration has changed.

### Positionality Statement

Working as students on a large scientific dataset like arXiv has introduced some possible bias into our results through the choices we made during the analysis. Because we are not experts in many of the scientific areas represented on arXiv, we had to rely on existing categories, paper metadata, and text-based models to define different research areas. We attempted to make our approach reproducible, for example by fixing the random seeds we used. However, other decisions, such as how to define the fields, what sample of papers to use, and what parameters to set for the clustering, may also have affected the results.

### Limitations

There are also several limitations to this work. We sampled the data by year and category, so our conclusions are limited to the arXiv data that was selected. Different scientific fields use arXiv in different ways and to different extents, and this can also change over time. Consequently, some fields may be better represented than others on arXiv.

Author identification is also imperfect. Authors are identified using normalized text, so individuals with the same normalized name may be incorrectly treated as the same person, while different name forms of the same person may be classified as different individuals. Also, in the earlier years of our analysis, we were limited by the lack of historical records of authors' previous publications.

Our measures of multidisciplinary publications are also imperfect. A publication may be categorized into more than one area on arXiv, but this does not necessarily mean the authors themselves come from different disciplines. Similarly, the category of an author's previous publications describes only part of that author's research interests.

Our embedding analysis was also restricted. We analyzed 3,000 papers, and HDBSCAN left many papers unassigned even after tuning the parameters. Additionally, our samples in several fields were relatively small for the topic-matching analysis. Consequently, results from the embedding analysis should be treated as exploratory.

Finally, we describe patterns and relationships in the data, but we do not prove what caused those changes. Many factors may have had an effect, including the growth of research disciplines, the development of large scientific collaborations, changes in publication practices, and increased use of arXiv.

If we had more time, we would further improve author-name identification, use larger samples, repeat sampling with different random seeds, test different field-grouping strategies, add confidence intervals, create embeddings of authors' previous work, and assess trends in author histories while controlling for team size and field composition.

## 6. Conclusions

The trends in scientific collaboration on arXiv over time vary greatly depending on the metric used to measure collaboration.

Research team size increased across the major fields, although the amount of growth varied considerably. Cross-field category activity also fluctuated over time instead of showing one continuous increase. The SBERT and HDBSCAN analysis showed that several physics-related fields grouped together semantically, while computer science and mathematics formed another strong group.

Analyzing the author history of the papers in our dataset also showed that more papers in 2025, compared with 2011, had at least one author pair with different previous research fields. However, at the individual pair level, the percentage of cross-field collaboration decreased. This shows that conclusions about collaboration can vary depending on how collaboration is defined and measured.

The main takeaway from this project is that scientific collaboration is multidimensional. Just because team size increases does not necessarily mean the research has become more interdisciplinary, and even if a paper covers several scientific areas, the individual authors may still have similar research backgrounds. Our study shows that examining several different measures together gives a better understanding of how scientific collaboration is changing.

In the future, further research could use larger and more balanced samples of publications, improve author identity matching, try different clustering methods, test different field definitions, and analyze authors' previous publications in more detail. These approaches could provide a clearer picture of the extent to which scientists are truly collaborating across research disciplines.



## Statement on AI Usage

- We use ChatGPT to help with the coding and explain parts of the analysis. 
- AI helped express technical ideas into an easier to understand language. It helped on how I should implement SBERT to my codes. AI helps writing out ideas to codes in shorter period of time. It helps debuging the code, and find where to implement. Without the AI, this project might take more than a semester to complete.
- Ethical concerns might be that it can make mistakes or overstate findings. That's why our group need to double check before submitting.


