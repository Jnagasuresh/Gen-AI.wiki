
# Gen AI Components:

## Encoding (Nemerical Representation):
**Encoding** is the process of transforming raw input — text, images, audio — into a numerical representation the model can work with. Think of it as translating human-readable data into a language math understands.

It is primarily conerting raw data into numerical form (Often sparce) without necessarily preserving semantic meaning.

 ***Types of Encodings:***
- One-hot encoding
- BOW (Bag of words)
- TF-IDF 
- N-grams
- BM25: BM25 is an improved extension of TF-IDF, but technically it is a ranking algorithm, not just an encoding method
- Glove: Glove (Global Vectors) is a count-based + Matric factorization-based.

## Embedding (Meaningful numerical representation):

**Embedding** is a specific kind of encoding that maps data into a continuous vector space, where similar things end up geometrically close together. Words with related meanings cluster nearby; unrelated ones stay far apart.

**Embeddings** are a learned form of encoding. Rather than arbitrary integers, each token gets mapped to a dense vector — typically 768 to 4096 numbers — in a high-dimensional space. The magic is that these vectors aren't hand-crafted; they emerge from training. The model learns that "cat" and "kitten" should land near each other, and "cat" and "finance" should not. This geometric relationship is what makes similarity search, retrieval, and reasoning possible.

![Embedding flow](https://github.com/Jnagasuresh/Gen-AI/blob/b71a10a368974d972fed1727bbf225f4e12c0dde/images/embedding_flow.png)

## Vectors:
