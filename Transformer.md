
# Transformer Architecture

### Self-attention = a word looking at other words in the same sentence to understand its meaning.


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

