
# Gen AI Components:

## Encoding (Numerical Representation):
**Encoding** is the process of transforming raw input — text, images, audio — into a numerical representation the model can work with. Think of it as translating human-readable data into a language math understands.

It is primarily converting raw data into numerical form (Often sparce) without necessarily preserving semantic meaning.

 ***Types of Encodings:***
- One-hot encoding: Each word gets its own slot -- exactly 1, everything else 0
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
A **Vector** is simply an ordered list of numbers. For instance [1, 0.82, -0.14, 0.53] is a 4-dimensional vector. 

Here is visual representation of the vector.
![vector_explainer](https://github.com/user-attachments/assets/2a7ebcf0-e692-4e69-8817-b695099b4710)

**In math/physcis**, a vectory is a quantity with both magnitude and direction, like mvoe 3 points right and 2 units up.

**In AI/ML**, a vector is just the list of numbers [3,2], the coordinates of that arrow's tip.
- Measure how similar two things are by computing the angle between their vectors (Cosine similarity)
- King - man + woman = queen (famous word vector arithmetic)



