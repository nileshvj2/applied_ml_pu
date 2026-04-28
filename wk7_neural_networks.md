# This document covers summarized notes of Neural Networks - FCNN, CNN, RNN and GAN.



# Fully Connected Neural Networks (FCNN)

## What is an FCNN?

A **Fully Connected Neural Network (FCNN)**, also known as a **Dense Neural Network** or **Multilayer Perceptron (MLP)**, is a neural network where:

> **Every neuron in one layer is connected to every neuron in the next layer.**

### Basic structure
Input Layer → Hidden Layer(s) → Output Layer


Each connection has:
- A **weight**
- A **bias**
- An **activation function**

---

## Why FCNN?

FCNNs are **general-purpose neural networks** used when:
- Data has **no spatial structure**
- Data has **no temporal order**
- Relationships between features are **global**

They are the **baseline architecture** in deep learning.

---

## Core Idea (Intuition)

An FCNN learns a mapping between inputs and outputs using:

\[
y = f(Wx + b)
\]

Where:
- \(x\) = input vector
- \(W\) = weight matrix
- \(b\) = bias
- \(f\) = activation function

---

## Key Characteristics

| Property | FCNN |
|--------|------|
| Input type | Fixed-size vectors |
| Connectivity | Fully connected |
| Memory | ❌ No |
| Structure awareness | ❌ None |
| Feature interaction | ✅ Global |

---

## Typical Use Cases

- Tabular data (finance, healthcare, marketing)
- Classification tasks
- Regression tasks
- Risk modeling and fraud detection
- Recommendation scoring
- Final layers in CNNs, RNNs, Transformers



## Advantages of FCNN

### ✅ 1. Simplicity
- Easy to understand and implement
- Great for beginners

---

### ✅ 2. Universal Function Approximation
- A sufficiently large FCNN can approximate **any continuous function**

---

### ✅ 3. Excellent for Tabular Data
- Often outperforms CNNs and RNNs on structured datasets

---

### ✅ 4. Global Feature Interaction
- Every input feature can influence every output neuron
- No locality constraints

---

## Limitations of FCNN

### ❌ 1. Parameter Explosion
\[
\text{Weights} = n_{input} \times n_{hidden}
\]

- Large models
- Overfitting risk

---

### ❌ 2. No Spatial or Temporal Awareness
- Cannot understand image layout
- Cannot capture sequence order

---

### ❌ 3. Fixed Input Size
- Cannot naturally handle variable-length inputs

---

### ❌ 4. Poor Scalability
- Memory-intensive for large input dimensions
- CNNs and Transformers scale better

---

## FCNN in Modern Deep Learning

FCNNs are rarely used alone but are **everywhere internally**:

- Classification heads
- Regression heads
- MLP blocks in Transformers
- Decision layers in hybrid models

Example:
Feature Extractor → FCNN → Output


---

## When to Use FCNN (Rule of Thumb)

✅ Use **FCNN** when:
- Data is tabular
- No spatial or temporal structure exists
- You need fast prototyping

❌ Avoid **FCNN** when:
- Data is image-based → use CNN
- Data is sequential → use RNN or Transformer
- Input dimensionality is very large

---

## One-Liner Summary (Interview-Ready)

> **FCNNs learn global relationships between features and work best for structured data, but they lack spatial and temporal awareness.**

# Convolutional Neural Networks (CNN)

## What is a CNN?

A **Convolutional Neural Network (CNN)** is a deep learning model designed to process data that has a **spatial structure**, such as images.

> **CNNs learn local patterns and spatial hierarchies using convolution and pooling operations.**

### Basic structure
``
Input → Convolution → Activation → Pooling → (Repeat)
→ Flatten → Fully Connected → Output
``

---

## Why CNN?

CNNs are specifically built for **grid‑like data** where:
- Spatial relationships matter
- Nearby values are correlated
- Patterns repeat across locations

Typical examples:
- Images
- Video frames
- Spectrograms
- 2D/3D sensor data

---

## Core Idea (Intuition)

Instead of connecting every input to every neuron (like FCNN), CNNs use:
- **Local receptive fields**
- **Shared weights (filters/kernels)**

A convolution operation:

\[
\text{Feature Map} = f(X * K + b)
\]

Where:
- \(X\) = input (image)
- \(K\) = convolution kernel
- \(*\) = convolution operation
- \(f\) = activation function

---

## Key Components of CNN

### 1. Convolution Layer
- Applies filters to detect features (edges, shapes, textures)
- Captures local spatial patterns

### 2. Activation Function
- Usually ReLU
- Adds non‑linearity

### 3. Pooling Layer
- Reduces spatial dimensions
- Makes features robust to small shifts

### 4. Fully Connected Layer
- Used at the end for classification or regression

---

## Key Characteristics

| Property | CNN |
|--------|-----|
| Input type | Grid / image |
| Structure awareness | ✅ Spatial |
| Parameter sharing | ✅ Yes |
| Translation invariance | ✅ Approx |
| Memory | ❌ No |
| Input size | Fixed |

---

## Why CNN over FCNN?

### ✅ 1. Fewer Parameters
- FCNN: every pixel connects to every neuron
- CNN: filters are reused across the entire image

✅ Result:
- CNNs are **more memory‑efficient**
- Less overfitting

---

### ✅ 2. Spatial Awareness
- CNN preserves **spatial structure**
- FCNN flattens images and loses positional information

Example:
- CNN knows **where** an edge is
- FCNN does not

---

### ✅ 3. Local Feature Learning
CNN learns features hierarchically:
- Early layers: edges
- Middle layers: shapes
- Deep layers: objects

FCNN:
- Learns everything at once
- No hierarchy

---

### ✅ 4. Translation Invariance
- CNN detects objects **anywhere in the image**
- FCNN is sensitive to position changes

---

### ✅ 5. Better Scalability
- CNN scales well to high‑dimensional inputs
- FCNN becomes impractical for images

---

## CNN vs FCNN (Direct Comparison)

| Aspect | CNN | FCNN |
|------|-----|------|
| Parameter count | Low | Very high |
| Handles images | ✅ Yes | ❌ Poor |
| Spatial structure | Preserved | Lost |
| Weight sharing | ✅ Yes | ❌ No |
| Overfitting risk | Lower | Higher |
| Scalability | High | Low |

---

## Typical Use Cases of CNN

- Image classification
- Object detection
- Facial recognition
- Medical imaging
- Autonomous driving
- Video analysis
- Pattern recognition

---

## CNN in Modern Deep Learning

CNNs are used in:
- Vision Transformers (hybrid CNN + Transformer)
- Backbone models (ResNet, EfficientNet, VGG)
- Edge and mobile AI (MobileNet)
- Feature extractors in multimodal systems

---

## When to Use CNN (Rule of Thumb)

✅ Use **CNN** when:
- Data has spatial structure
- Local patterns matter
- Input dimensionality is large (images)

❌ Avoid CNN when:
- Data is tabular → use FCNN
- Data is sequential → use RNN or Transformer

---

## One‑Liner Summary (Interview‑Ready)

> **CNNs are designed for spatial data and outperform FCNNs on images by preserving spatial structure, reducing parameters, and learning hierarchical features.**

# RNN (Recurrent Neural Networks)?

**RNNs are designed for sequential data**, where **order and temporal dependency matter**.

**Key idea:**  
> An RNN **remembers past information** and uses it to influence the current output.

It does this via a **hidden state** that is carried forward step by step.

### Typical data where RNNs make sense
- Time series (stock prices, sensor data)
- Text / language (sentences, documents)
- Speech and audio
- Event streams (logs, user actions)

---

# Applications of RNN
- Image captioning
- Stock value predictions
- Sentiment classification - +ve, -ve, neutral
- Speech recognition

## CNN vs RNN: Core Difference (Intuition)

| Aspect | CNN | RNN |
|------|-----|-----|
| Designed for | Spatial patterns | Sequential patterns |
| Input assumption | Fixed-size, independent locality | Ordered sequence |
| Memory of past | ❌ No (stateless) | ✅ Yes (stateful) |
| Handles variable length | ⚠️ Limited | ✅ Naturally |
| Primary strength | Feature extraction | Temporal dependency |

---

## Why RNN Over CNN?

### ✅ 1. RNNs Model **Sequence Order**
Example:
- **“Dog bites man”** vs **“Man bites dog”**

CNNs treat these almost the same unless heavily engineered.  
RNNs process tokens **in order**, so meaning changes naturally.

---

### ✅ 2. RNNs Have **Temporal Memory**
RNNs maintain a hidden state:

\[
h_t = f(x_t, h_{t-1})
\]

This enables:
- Context from earlier steps
- Dependencies across time
- Stateful inference (what happened before matters)

CNNs:
- See only a fixed window
- No intrinsic memory beyond that window

---

### ✅ 3. RNNs Handle **Variable-Length Sequences**
Examples:
- Sentences of different lengths
- Audio clips of different duration
- Log streams

CNNs usually require:
- Padding
- Truncation
- Fixed input sizes

RNNs:
- Process until sequence ends
- Need no architectural change

---

### ✅ 4. RNNs Support **Many-to-One / Many-to-Many Mappings**
Examples:
- Sentiment analysis: sentence → label (many-to-one)
- Machine translation: sentence → sentence (many-to-many)
- Speech recognition: audio → text


CNNs are primarily:
- One-to-one or many-to-one (with extra tricks)

---

## When CNNs Can Outperform RNNs

CNNs can be better when:
- Patterns are local
- Long-term memory is **not critical**
- Speed and parallelism matter

Examples:
- Keyword spotting
- Character-level text classification
- Short-context time series classification

**Why?**
- CNNs are fully parallelizable
- RNNs are inherently sequential → slower

---

## Modern Context: Why Pure RNNs Are Used Less Today

### Classic RNN problems
- Vanishing gradients
- Exploding gradients
- Poor long-range dependency modeling

### Improvements

**- LSTM (RNN)**

![alt text](rnn_lstn.png)

**- GRU(RNN)**
![alt text](image.png)

*Please note - With LSTM/GRU improvement RNN is still sequential → limited scalability*


### Today’s landscape
- **Transformers** dominate NLP
- **Temporal CNNs (TCN)** compete in time-series
- RNNs still useful for:
  - Streaming data
  - Low-latency inference
  - Edge / on-device models

---

## Rule of Thumb

✅ Use **RNN / LSTM / GRU** when:
- Order matters
- Past context matters
- Input lengths vary
- Data arrives sequentially or as a stream

✅ Use **CNN** when:
- Patterns are local
- High parallelism is needed
- Temporal dependencies are short

✅ Use **Transformers** when:
- Long-range dependencies matter
- Large-scale training is feasible
- Parallel execution is required

---

## One-Liner Summary (Interview-Ready)

> **CNNs extract spatial features; RNNs model temporal dependencies.  
RNNs have memory, making them better for ordered, sequential data where past context matters.**


---

## FCNN vs CNN vs RNN

| Aspect | FCNN | CNN | RNN |
|------|------|-----|-----|
| Structure handled | None | Spatial | Temporal |
| Parameter sharing | ❌ No | ✅ Yes | ✅ Yes |
| Memory | ❌ No | ❌ No | ✅ Yes |
| Variable-length input | ❌ No | ❌ No | ✅ Yes |
| Best suited for | Tabular data | Images | Sequences |

---

# Generative Adversarial Networks (GAN)

## What is a GAN?

A **Generative Adversarial Network (GAN)** is a deep learning framework where **two neural networks compete against each other** in a game-theoretic setting to generate realistic synthetic data.

> **A Generator creates fake data, and a Discriminator tries to tell real from fake. They train together until the Generator produces data indistinguishable from real.**

### Basic structure
```
Random Noise (z) → Generator → Fake Data
                                    ↓
Real Data ──────────────→ Discriminator → Real or Fake?
```

Introduced by **Ian Goodfellow et al. (2014)**.

---

## Why GAN?

GANs are built for **generative tasks** where:
- You need to create **new, realistic samples** from a learned distribution
- No explicit density estimation is required
- The goal is to **synthesize** rather than classify or predict

Typical examples:
- Image generation (faces, artwork, landscapes)
- Data augmentation for imbalanced datasets
- Image-to-image translation (style transfer, colorization)
- Super-resolution and inpainting

---

## Core Idea (Intuition)
![alt text](gan.png)

GANs use a **minimax game** between two networks:

\[
\min_G \max_D \; \mathbb{E}_{x \sim p_{data}}[\log D(x)] + \mathbb{E}_{z \sim p_z}[\log(1 - D(G(z)))]
\]

Where:
- \(G\) = Generator — maps random noise \(z\) to synthetic data
- \(D\) = Discriminator — outputs probability that input is real
- \(p_{data}\) = real data distribution
- \(p_z\) = noise distribution (usually Gaussian or uniform)

**Training dynamics:**
1. **Discriminator** learns to distinguish real from fake
2. **Generator** learns to fool the Discriminator
3. At equilibrium, \(D(x) = 0.5\) — it cannot tell the difference

---

## Key Components of GAN

### 1. Generator (G)
- Takes random noise vector \(z\) as input
- Outputs synthetic data (e.g., an image)
- Typically uses transposed convolutions (for images) or Dense layers
- Goal: produce data that looks real

### 2. Discriminator (D)
- Takes real or fake data as input
- Outputs a probability (real vs. fake)
- Typically uses convolutions (for images) or Dense layers
- Goal: correctly classify real vs. generated data

### 3. Loss Function
- Adversarial loss based on the minimax objective
- Generator and Discriminator losses are computed separately
- Both networks update alternately during training

---

## Key Characteristics

| Property | GAN |
|--------|-----|
| Input type | Random noise → synthetic output |
| Task type | Generative (unsupervised / semi-supervised) |
| Architecture | Two competing networks (G + D) |
| Training method | Adversarial (minimax game) |
| Output | New data samples |
| Explicit density | ❌ No |

---

## Types of GANs

| Variant | Key Feature |
|---------|-------------|
| **Vanilla GAN** | Original architecture with Dense layers |
| **DCGAN** | Uses deep convolutional layers for stable image generation |
| **CGAN (Conditional GAN)** | Conditions generation on class labels or other inputs |
| **WGAN** | Uses Wasserstein distance for more stable training |
| **CycleGAN** | Unpaired image-to-image translation (e.g., horse ↔ zebra) |
| **StyleGAN** | Fine-grained control over generated image style and features |
| **Pix2Pix** | Paired image-to-image translation (e.g., sketch → photo) |

---

## Advantages of GAN

### ✅ 1. High-Quality Generation
- Produces sharp, realistic images and data
- No blurriness issues common in variational methods

### ✅ 2. No Explicit Density Estimation
- Learns to sample from the data distribution implicitly
- No need to define the probability distribution analytically

### ✅ 3. Versatile Applications
- Image synthesis, style transfer, data augmentation, super-resolution, drug discovery, music generation

### ✅ 4. Unsupervised Learning
- Can learn from unlabeled data
- Generator discovers structure without explicit labels

---

## Limitations of GAN

### ❌ 1. Training Instability
- Generator and Discriminator must stay balanced
- Training can diverge or oscillate

### ❌ 2. Mode Collapse
- Generator may produce limited variety of outputs
- Fails to capture the full data distribution

### ❌ 3. Hard to Evaluate
- No single objective metric for generation quality
- Common metrics: FID (Fréchet Inception Distance), IS (Inception Score)

### ❌ 4. No Inference of Latent Representations
- Unlike autoencoders, standard GANs cannot encode data back to latent space
- Variants like BiGAN/ALI address this

---

## GAN vs Other Architectures

| Aspect | FCNN | CNN | RNN | GAN |
|------|------|-----|-----|-----|
| Primary task | Classification / Regression | Spatial feature extraction | Sequence modeling | Data generation |
| Structure handled | None | Spatial | Temporal | Learned distribution |
| Training method | Supervised | Supervised | Supervised | Adversarial |
| Output | Prediction | Prediction | Prediction | New data samples |
| Two networks | ❌ No | ❌ No | ❌ No | ✅ Yes (G + D) |

---

## Typical Use Cases of GAN

- Photorealistic image generation (faces, art)
- Data augmentation for small or imbalanced datasets
- Image super-resolution (enhancing low-res images)
- Image-to-image translation (satellite → map, sketch → photo)
- Text-to-image synthesis
- Video generation and prediction
- Medical image synthesis
- Anomaly detection

---

## When to Use GAN (Rule of Thumb)

✅ Use **GAN** when:
- You need to **generate new realistic data**
- Data augmentation is required
- Image synthesis or transformation is the goal
- No explicit probability model is needed

❌ Avoid GAN when:
- You need classification or regression → use FCNN / CNN
- You need sequence prediction → use RNN / Transformer
- Stable, reproducible training is critical
- You need latent space inference → consider VAE

---

## One-Liner Summary (Interview-Ready)

> **GANs use two competing networks — a Generator and a Discriminator — to produce realistic synthetic data, excelling at image generation, style transfer, and data augmentation.**

---

