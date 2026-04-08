
git merge --squash <feature-branch>
git rebase -i HEAD~10
  -- Git push -f


### 4th APR, 2026

## Encoding and Embedding
### One Hot Encoding (Word presence) -> "Is the word present or not?"
 - Convert data into 0's and 1's -> 1 represents Hot, 0 represent cold
 - This representation uses in "Text classification" and "Logistic Regression"

#### Pros
#### Cons
 - Sparse Matrix Mostly zero's -> memory waste
 - Sparse matrix means huge vector size but very little useful information
 - Vocabulary size = 10000 words
 - High Dimensionality vocabulary increase -> vector size increase
 - No Semantic Understanding similar words also seems unrelated
 - OOV (out of vocabular) Problem could not handle new words

### Bag of Words (Word count) 
      -> "How many time does the word appear"

#### Pros
1. Easy to implement, Very Simple logic, Just count word occurrences, no complex math required
2. Captures word frequency shows how often a word appears
    More occurrences -> higher importance
3. Works well
#### Cons
  1. Ignore words order, sentence meaning can change, but Bow won't notice
  Example:
"dog bites man"
"man bites dog"
Same BOW representation
2. No Semantic understanding
   Similar words are treated completed different 
   Example
   "Like" vs "Love"
    No relation captured
 3. HIgh dimentionality
    Vocabular size = Vector size
    Large datasets -> whose vectors
4. Sparse representation
   Most of the values are 0, memory inefficient
5. OOV (out of vocabulary) problem, new words can be handled
6. Overemphasizes frequent words, Repeated words may dominate
EG:
 "movie movie movie"
  Gets high importance even if not meaningful


### TF-IDF (Term Frequency-Inverse Document Frequency)(Count + importance weighting) -> "How important is the word in this document?"
 - It reduces the weight of common words and increases the weigh of more informative words

### Embeddings (Semantic + )


Vector: Collection of numbers