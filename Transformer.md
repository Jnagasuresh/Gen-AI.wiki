
# Transformer Architecture

## What and why Transformers:
 Transformers in natural language processing (NLP) are a type of deep learning model that use self-attention mechanisms to analyze and process natural language data. They are encoder-decoder models that can be used for many application, including machine translation.

- Example: Language Translation -> Google Translation app

- Before this Transformer, AI models (like LSTMs and standard Encoder-Decoders) were like people reading a book word-by-word, often forgetting the beginning of the chapter by the time they reached the end. The Transformer changed this by allowing the model to look at the entire text at once.

#### **The Problems with Previous Architectures(RNNs & Long Short-term Memory(LSTM) networks**

Prior to Transformers, the industry relied on Recurrent Neural Networks (RNNs) and Long Short-Term Memory (LSTM) networks. They faced three massive "bottlenecks":

**A.** The Sequential Bottleneck (No Parallelism)
LSTMs process data step-by-step. To understand the 10th word in a sentence, the model must first process words 1 through 9 in order.  

The Problem: You cannot use the full power of modern GPUs. If you have a massive dataset, you can't split the sentence across multiple processors because each step depends on the one before it. This made training extremely slow and expensive.

**B.** The Vanishing Gradient (Short-Term Memory)
Even though LSTMs were designed to have "memory," they still struggle with Long-Range Dependencies.  

The Problem: In a long paragraph, the mathematical signal (the "gradient") from the first sentence becomes so weak by the time it reaches the last sentence that the model "forgets" the original context. This is known as the Vanishing Gradient problem.

**C.** The "Information Bottleneck" in Encoder-Decoders
In older Encoder-Decoder setups, the Encoder would try to squash an entire 50-word sentence into a single, fixed-size vector (called a Context Vector).  

The Problem: Imagine trying to summarize an entire legal contract into one single sentence. You’re bound to lose critical details. The Decoder then has to try and rebuild the output from that one tiny, overloaded vector.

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

**Encoder side** — the encoder reads the full input simultaneously. Steps 1–3 convert raw tokens into positionally-aware vectors. Steps 4–7 form one encoder block: self-attention lets every token look at every other token, then a feed-forward network processes each token independently. Both sub-layers use residual connections + layer norm to stabilize training. This block repeats N times (typically 6 in the original paper), building richer representations with each pass. The final encoder output produces the Key (K) and Value (V) matrices that the decoder will use.

**Decoder side** — the decoder generates tokens one at a time, auto-regressively. Step 1's "shifted right" means the target sentence is offset by one position during training (the model predicts the next word, not the current one). Steps 4–6 form the first sub-block: masked self-attention ensures the decoder can only see past tokens, not future ones. Step 7 is the crucial cross-attention — the decoder's Query (Q) vectors attend to the encoder's K and V outputs, which is how the model connects source and target. Steps 9–10 are another FFN + norm block. Step 11's linear layer projects the hidden states to vocabulary size, and softmax picks the next token.


[Transformer paper](https://jalammar.github.io/illustrated-transformer/)

## Transformer architecture diagram:

<img width="727" height="1024" alt="image" src="https://github.com/user-attachments/assets/2ef7aaac-9129-463d-8b55-aae9f22585ac" />

## Positional encoding
“dog bites man” ≠ “man bites dog”
