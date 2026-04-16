# SI 345 Winter 2026
## Demonstration of Understanding #3: Text Processing

**Due:** Monday, March 10, 2026 at 11:59 PM  
**Points:** 600  
**Covers:** Lectures 10-14 (Regular Expressions I-II, NLP Fundamentals, Linguistic Analysis, Text Classification and Sentiment)

---

## Overview

This Demonstration of Understanding asks you to apply text processing techniques to explore and extract insights from real-world text data. You'll work with regular expressions to clean and extract structured information, use NLTK for linguistic analysis, and apply sentiment analysis and feature extraction to understand patterns in language.

The goal is to demonstrate that you understand not just *how* to use these tools, but *why* certain approaches work better for specific text processing tasks — and when to reach for regex versus NLP libraries.

---

## The Scenario

You're a data analyst for a consumer advocacy organization that monitors online product reviews. The organization has collected a large corpus of customer reviews across multiple product categories and wants to understand:
- The overall sentiment landscape across categories
- Which products generate the most passionate responses (positive and negative)
- What linguistic features distinguish high-rated from low-rated reviews
- Key topics, entities, and phrases that appear in reviews

Your task is to build a text processing pipeline that cleans, analyzes, and extracts insights from this review corpus.

---

## The Data

You have one dataset of customer reviews:

**Product reviews** (`product_reviews.csv`):
- `review_id`: Unique identifier (e.g., "REV-00142")
- `product_name`: Name of the product
- `category`: Product category ("Electronics", "Kitchen", "Books", "Outdoor", "Beauty")
- `rating`: Star rating (1-5)
- `review_date`: Date of review (various formats — see note below)
- `reviewer_location`: City, State or City, ST format (inconsistent)
- `review_text`: Full text of the review
- `helpful_votes`: Number of "helpful" votes the review received
- `verified_purchase`: Whether the purchase was verified ("Yes", "No", or "TRUE"/"FALSE", perhaps other values)

The dataset contains approximately 5,000 reviews spanning 2022-2024 across 40 different products. **Note:** Several columns contain real-world messiness that will require cleaning before analysis.

---

## Your Tasks

### Part 1: Data Cleaning with Regular Expressions

Use regular expressions to clean and standardize the dataset before deeper analysis.

1. **Standardize the `review_date` column.** Dates appear in multiple formats, including `MM/DD/YYYY`, `Month DD, YYYY`, and `YYYY-MM-DD`. Use `re.sub()` (or pandas `.str.replace()`) to convert all dates to ISO format (`YYYY-MM-DD`). Show that your conversion works by displaying a sample of before/after values.

2. **Standardize the `verified_purchase` column.** Values appear as `"Yes"`, `"No"`, `"TRUE"`, `"FALSE"`, `"true"`, `"false"`, and occasionally `"Y"` or `"N"`. Write a function using regex to normalize all values to `True` or `False` (boolean).

3. **Extract structured information from `review_text`.** Write regex patterns to extract the following from each review where present:
   - Any email addresses mentioned (e.g., "contact us at support@brand.com")
   - Any URLs or website references
   - Any price mentions (e.g., "$24.99", "24 dollars")

   For each, create a new column in the DataFrame containing the extracted values (or `None` if not found). Report how many reviews contained each type of extracted information.

4. **Clean the `reviewer_location` column.** Standardize it so that all locations follow a `City, ST` format (two-letter uppercase state abbreviation). Remove any entries that can't be parsed into this format. Report how many rows were cleaned versus dropped.

**In your screencast:** Explain your regex patterns for at least two of the four tasks. Walk through how you built and tested the pattern — don't just show the final solution.

---

### Part 2: Text Normalization and Preprocessing

Build a reusable text cleaning pipeline for the `review_text` column.

1. **Build a preprocessing function** that takes a raw review string and returns a list of cleaned, normalized tokens. Your pipeline should:
   - Lowercase all text
   - Tokenize using NLTK's `word_tokenize()`
   - Remove stopwords (using NLTK's English stopword list)
   - Remove punctuation and non-alphabetic tokens
   - Lemmatize using `WordNetLemmatizer` with POS-aware lemmatization (not just the default noun lemmatization)

2. **Apply your pipeline** to all reviews and store the cleaned token lists in a new column (`cleaned_tokens`).

3. **Compare stemming vs. lemmatization** on a sample of 5-10 reviews from the dataset. Show the differences side by side and briefly comment on which approach is more appropriate for this analysis and why.

4. **Create a domain-specific stopword list.** Examine the most frequent tokens in the cleaned corpus. Identify 10-15 words that appear frequently but are specific to the review genre rather than meaningful content (e.g., "product", "item", "bought"). Add these to your stopword list and re-run your pipeline. Show how the top-30 word frequency list changes.

**In your screencast:** Explain the design choices in your pipeline. Why use POS-aware lemmatization? When would it make sense *not* to remove stopwords?

---

### Part 3: Frequency Analysis and Linguistic Features

Analyze linguistic patterns across the review corpus.

1. **Word frequency analysis.** Using your cleaned tokens, compute the top 30 most frequent words overall. Then compute the top 20 most frequent words *separately* for each rating level (1-star through 5-star). Visualize the results (a bar chart or heatmap works well here — use your judgment).

2. **N-gram analysis.** Extract the top 20 bigrams and top 10 trigrams from the full cleaned corpus. Then compare: what are the most common bigrams in 1-star reviews versus 5-star reviews? Present your findings clearly.

3. **Named Entity Recognition.** Apply NLTK's `ne_chunk()` to a sample of at least 200 reviews. Extract all named entities and report:
   - The most frequently mentioned ORGANIZATION entities
   - The most frequently mentioned PERSON entities (if any)
   - Any patterns you notice about what types of entities appear most

4. **Vocabulary richness analysis.** Calculate the Type-Token Ratio (TTR = unique tokens / total tokens) for reviews in each product category. Do some categories produce richer, more varied language? Discuss what this might mean.

**In your screencast:** Discuss what the n-gram comparison between 1-star and 5-star reviews reveals. What linguistic fingerprints distinguish positive from negative reviews beyond just sentiment words?

---

### Part 4: Sentiment Analysis

Apply VADER sentiment analysis to understand the emotional landscape of the reviews.

1. **Compute VADER sentiment scores** for all reviews. Add the four VADER scores (`pos`, `neg`, `neu`, `compound`) as new columns to your DataFrame.

2. **Validate against star ratings.** Create a visualization showing how compound sentiment scores relate to star ratings. Do 5-star reviews actually score more positive than 3-star reviews? Are there interesting outliers? Identify and examine 3-5 reviews that have unexpected sentiment/rating combinations (e.g., high stars but negative sentiment, or vice versa) and discuss possible explanations.

3. **Sentiment by category.** Compare average sentiment scores across product categories. Are some categories more polarized (high variance in compound scores) than others? Visualize this comparison.

4. **Sentiment vs. helpfulness.** Explore the relationship between a review's sentiment and its `helpful_votes`. Do more extreme reviews (very positive or very negative compound scores) tend to receive more helpful votes? Create a visualization and discuss your findings.

**In your screencast:** Discuss at least one specific outlier review — show the text, its star rating, and its VADER scores. Explain why you think the discrepancy exists and what this reveals about VADER's capabilities and limitations.

---

### Part 5: Integrated Analysis Pipeline

Build a comprehensive analysis that brings together regex, NLP, and sentiment techniques to answer a specific question of your choosing.

1. Choose **one focused question** to investigate. Here are some ideas, or generate your own:
   - "Do verified purchasers write more positive reviews than non-verified purchasers, and does their language differ?"
   - "What distinguishes 'helpful' reviews from 'unhelpful' reviews linguistically?"
   - "How do reviews for Electronics differ from reviews for Books in terms of vocabulary, sentiment, and linguistic complexity?"
   - "What makes a review credible? Can we identify patterns in the language of highly-voted reviews?"

2. **Build your analysis** using at least three of the following techniques covered in Lectures 10-14:
   - Regex extraction or cleaning
   - Tokenization and preprocessing pipeline
   - Frequency or n-gram analysis
   - POS tagging or NER
   - Sentiment analysis (VADER)

3. **Present your findings clearly.** Include at least two visualizations that support your conclusions. Your analysis should tell a coherent story, not just list statistics.

**In your screencast:** Walk through your question, your analytical approach, and your findings. Explain why you chose the techniques you did, and what you would investigate next if you had more time.

---

## Submission Requirements

Submit three components on Canvas:

### 1. Jupyter Notebook (300 points)
- Well-organized with clear section headers for each part
- Code that runs without errors from top to bottom
- Markdown cells explaining the purpose and approach for each task
- All regex patterns should have brief comments explaining the pattern structure
- Outputs (DataFrames, printed results, visualizations) visible in the notebook

### 2. Screencast (150 points)
- **3-5 minutes** walking through your notebook; if your presentation exceeds 5 minutes only the first 5 minutes will be used for assessment
- Explain your design choices: Why did you choose these approaches?
- Walk through at least one regex pattern in detail, explaining how it works
- Discuss what you learned from the sentiment analysis and linguistic analysis
- Highlight any surprising findings

**Recording tips:**
- Use Zoom, QuickTime, or similar screen recording software
- Ensure your voice is clear
- Show your notebook while you talk through it

### 3. Written Reflection (150 points)
- **Approximately 1 page** (around 400 words)
- Reflect on what you learned about:
  - When regex is the right tool versus NLP libraries
  - The tradeoffs involved in text preprocessing decisions (e.g., removing stopwords, stemming vs. lemmatization)
  - What sentiment analysis can and cannot tell us about text
  - How your understanding of text as data evolved
- Discuss specific moments where something "clicked" for you
- Be honest about what you're still working to understand

---

## Grading Rubric (600 points total)

### Code Solution (300 points)

| Criterion | Excellent (90-100%) | Good (80-89%) | Developing (70-79%) | Needs Work (<70%) |
|-----------|-------------------|---------------|-------------------|------------------|
| **Correctness** (100 pts) | All tasks complete and accurate; regex patterns match intended targets; NLP pipeline works correctly | Minor errors; most tasks correct and approaches appropriate | Several errors; basic tasks work but some incorrect or naive approaches | Many errors; fundamental misunderstandings of regex or NLP techniques |
| **Code Quality** (75 pts) | Clean, well-organized, commented; regex patterns explained; functions used appropriately | Generally clean; some organization issues | Messy or hard to follow; minimal explanation of patterns | Poorly organized; difficult to understand |
| **Analytical Depth** (75 pts) | Goes beyond mechanical completion; interprets results, identifies patterns, asks follow-up questions | Good analysis; some interpretation of results | Completes tasks but doesn't discuss what results mean | Results presented without interpretation |
| **Technical Proficiency** (50 pts) | Excellent use of regex, NLTK, VADER, and pandas string methods; efficient and idiomatic code | Good use of tools; some inefficiencies | Basic tool use; misses useful features | Heavy reliance on non-idiomatic approaches; misses key capabilities |

### Screencast (150 points)

| Criterion | Excellent (90-100%) | Good (80-89%) | Developing (70-79%) | Needs Work (<70%) |
|-----------|-------------------|---------------|-------------------|------------------|
| **Explanation Quality** (75 pts) | Clear reasoning about technique choices; explains *why* not just *what*; walks through regex logic | Generally clear; some decisions explained | Vague explanations; mostly describes what the code does | Unclear or missing explanations |
| **Technical Communication** (45 pts) | Articulates patterns and insights effectively; connects findings to real-world meaning | Generally identifies insights; some context | Limited insights; surface-level observations | Misses key patterns or misinterprets results |
| **Presentation** (30 pts) | Clear audio/video; well-paced; engaging | Generally good quality; minor issues | Some quality issues; pacing problems | Poor quality or very hard to follow |

### Reflection (150 points)

| Criterion | Excellent (90-100%) | Good (80-89%) | Developing (70-79%) | Needs Work (<70%) |
|-----------|-------------------|---------------|-------------------|------------------|
| **Depth of Reflection** (60 pts) | Thoughtful analysis of learning process; specific insights about text processing tradeoffs | Good reflection; some specificity | Surface-level reflection; vague | Minimal reflection; very generic |
| **Metacognitive Awareness** (45 pts) | Clear articulation of decision-making process and why certain approaches were chosen | Some awareness of process | Limited metacognitive insight | Little awareness shown |
| **Honesty & Growth Mindset** (45 pts) | Authentic struggles and growth described; learning-focused | Generally honest; growth-oriented | Some authenticity; more focused on performance than learning | Defensive or grade-focused |

---

## Example Success Criteria

**What "Excellent" Looks Like:**

**Code:**
- Regex patterns are explained inline: `r'\b\$\d+(?:\.\d{2})?\b'  # matches $24.99 or $24, not partial matches`
- Pipeline function is well-structured with clear docstring explaining each step
- Results are interpreted: "The top bigrams in 1-star reviews cluster around broken functionality ('stopped working', 'doesn't work'), while 5-star bigrams are about value and quality ('highly recommend', 'great product')."
- Part 5 tells a clear story with well-chosen visualizations

**Screencast:**
- "I used a lookbehind assertion here — `(?<=\$)\d+` — because I only want the digits *after* a dollar sign, not the sign itself in my match."
- "I was surprised that 3-star reviews had the highest vocabulary richness. My hypothesis is that ambivalent reviewers try harder to articulate nuance."
- "VADER gave this 2-star review a positive compound score. When I read the text, I see the reviewer was being sarcastic — VADER doesn't handle sarcasm well."
- Natural, conversational tone; within time limit

**Reflection:**
- "I initially tried to normalize dates with a single regex, but I kept breaking one format when I fixed another. I eventually split it into three separate substitutions — one for each format — which was less elegant but much easier to reason about."
- "I was surprised how much the domain-specific stopword list mattered. Before adding words like 'product' and 'item', my frequency analysis was dominated by generic review vocabulary that told me nothing about what reviewers actually cared about."
- "I still find it hard to know when to use stemming vs. lemmatization without just trying both. The POS-aware lemmatization produced better results but required extra code that I initially thought was overkill."

---

## Important Notes

**On the regex sections:**
- Build and test your patterns incrementally — add complexity one piece at a time
- Use `re.IGNORECASE` where case variation is expected
- Use [regex101.com](https://regex101.com) to prototype and debug patterns before putting them in your notebook
- Comment your patterns; a pattern like `r'(?<=\$)\d+(?:\.\d{2})?'` is not self-documenting

**On the NLP pipeline:**
- Remember that POS-aware lemmatization requires mapping NLTK POS tags (e.g., `'VBG'`) to WordNet POS constants (e.g., `wordnet.VERB`) — lecture notebooks have an example function
- Stopword decisions matter more than they seem; document what you chose to keep or remove and why
- `ne_chunk()` works best on sentences, not on already-tokenized word lists

**On VADER:**
- VADER is designed for social media and review text; it handles capitalization, punctuation, and emoticons
- The compound score is your primary measure of overall sentiment; use a threshold (e.g., compound ≥ 0.05 = positive, ≤ -0.05 = negative) to create categorical labels if needed
- VADER struggles with sarcasm, domain jargon, and very long sentences

**Common Pitfalls to Avoid:**
- Greedy regex matching that captures too much — use non-greedy `*?` and `+?` where appropriate
- Forgetting to handle `NaN` values before applying string operations
- Applying lemmatization without POS tags (defaults to noun, which produces incorrect results for verbs and adjectives)
- Drawing conclusions from sentiment scores without reading actual example texts

---

## FAQs

**Q: Do I need to generate the dataset myself?**  
A: The dataset (`product_reviews.csv`) will be provided on Canvas. It has been intentionally constructed with real-world messiness to give your regex and cleaning work something meaningful to do.

**Q: My regex for dates handles two of the three formats but not the third. Is that okay?**  
A: Partial credit is available, but aim to handle all three. If you're stuck, explain in your screencast what the challenge is — demonstrating that you understand *why* it's hard is itself valuable.

**Q: Can I use spaCy instead of NLTK?**  
A: Stick to NLTK for Parts 2-3 since that's what the course covered. For Part 5, if you want to incorporate spaCy as a supplement, that's fine — but NLTK should remain the foundation.

**Q: How many reviews do I need to process for the NER task?**  
A: At least 200. NER is computationally slower than other operations; you don't need to run it on all 5,000 reviews for full credit.

**Q: My Part 5 analysis is getting complex. How much is too much?**  
A: Focus on clarity and coherence over complexity. A tight analysis of one well-chosen question is better than a scattered analysis of four questions. Your screencast should be able to explain your Part 5 question, approach, and findings in 1-2 minutes.

---

## Remember

This DoU asks you to demonstrate understanding of:
- **When** to use regular expressions versus NLP libraries — and when both are needed
- **Why** preprocessing decisions (stopwords, lemmatization, domain vocabulary) affect downstream analysis
- **How** to read and interpret text analysis results, not just produce them

Text data is messy in ways that tabular data is not. Part of what you're demonstrating is the ability to work carefully through that messiness and arrive at meaningful insights.

Good luck! Start early — getting your cleaning pipeline right in Part 1 makes everything else easier.
