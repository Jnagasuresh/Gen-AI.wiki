
# Transformer Architecture

### Self-attention = a word looking at other words in the same sentence to understand its meaning.

- Eg: Apple(company) launched a new phone while I was eating the apple (fruit) -> self-attention will understand the apple is a fruit or it is iphone company very well 
- Eg2: I went to the bank to deposit money, then sat by the river bank
- Eg3: The bass guitar was so loud it disturbed the bass fish in the pond.
- Eg4: They were too close to the door to close it.
- Eg5: "The farmer taught his sow to sow seeds." → First "sow" = female pig, second "sow" = to plant.
- Eg6: "The trophy didn't fit in the suitcase because it was too big." → What is too big — the trophy or the suitcase? ("it" → trophy)
- Eg7: "The trophy didn't fit in the suitcase because it was too small." → Same sentence, one word changed. Now "it" → suitcase. Humans resolve this instantly; it stumped older NLP systems.
- Eg8: "The keys to the cabinet are on the table."
→ "keys" is the subject, not "cabinet" — the verb "are" must agree with "keys", not the nearby "cabinet". RNNs often got this wrong at long distances.

Encoder side:
1. Input sequence
2. Input embedding
3. Positional Encoding
4. Self-attention (Multi-headed attention)
5. Add & Layer Normalization
6. Feed forward Network (ANN)
7. Residual Connection + Layer Normalization
8. Repeat encoder block N times ( Same process in each block)

Decoder Side:
1. Output sequence (Shifted right)
2. Output sequence embedding (dimension ~512)
3. Postional encoding
4. Masked Multi-head Attention
5. Add & Layer Normalization
6. Residual connection
7. Cross Attention (Encoder + Decoder interaction)
8. Add & Layer Normalization
9. Feed Forward Network
10. Add & Layer Normalization
11. Linear layer

[Transformer paper](https://jalammar.github.io/illustrated-transformer/)

## Transformer architecture diagram:

<img width="727" height="1024" alt="image" src="https://github.com/user-attachments/assets/2ef7aaac-9129-463d-8b55-aae9f22585ac" />

## Positional encoding
“dog bites man” ≠ “man bites dog”
