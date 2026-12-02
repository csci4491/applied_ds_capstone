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


## 6. Conclusions



## Statement on AI Usage

- We use ChatGPT to help with the coding and explain parts of the analysis. 
- AI helped express technical ideas into an easier to understand language. It helped on how I should implement SBERT to my codes. AI helps writing out ideas to codes in shorter period of time. It helps debuging the code, and find where to implement. Without the AI, this project might take more than a semester to complete.
- Ethical concerns might be that it can make mistakes or overstate findings. That's why our group need to double check before submitting.


