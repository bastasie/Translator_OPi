

OPi-NLP v5.1

Operator-Projected Interference Neural Translation System

OPi-NLP is a data-efficient sequence-to-sequence translation system designed to study how far structural operators and rational attention fields can go under extreme data constraints.

Unlike modern large-scale translation systems, OPi-NLP is intentionally trained on very small datasets (≈500 KB) to expose the difference between:

statistical memorization

and operator-level generalization


This repository contains a self-contained PyTorch implementation that:

downloads real English–Arabic parallel data directly (no external libraries)

builds vocabularies from scratch

trains a bidirectional GRU encoder–decoder

introduces a custom OPi Rational Attention Field

evaluates via direct sequence generation



---

Key Characteristics

No pretraining

No external NLP libraries

No tokenizers beyond whitespace

Deterministic failure modes

Interpretable attention dynamics

Graceful degradation under data scarcity


This project is intended for:

scientific experimentation

low-resource language research

interpretability studies

operator-based ML exploration


It is not intended to compete with production translation systems.


---

Architecture Overview

Encoder: Bidirectional GRU

Decoder: GRU with attention

Attention: OPi Rational Field

attention score = numerator / denominator

explicitly avoids softmax-only energy collapse


Teacher forcing with stochastic mixing

Characteristic repetition and logic-operator failures are expected and studied, not bugs



---

Dataset

Source: Tatoeba Project (via manythings.org)

Automatically downloaded using Python standard library

Limited to 10,000 sentence pairs by default

Typical usable training size ≈ 400–600 KB



---

Requirements

Python 3.8+

PyTorch

Internet access (only for initial dataset download)


No other dependencies.


---

Running the System

python opi_nlp.py

The script will:

1. Download and cache the dataset


2. Build vocabularies


3. Train the model


4. Run random inference examples




---

What This Project Is Not

❌ Not a commercial MT system

❌ Not optimized for BLEU benchmarks

❌ Not a drop-in replacement for transformers

❌ Not trained on web-scale data


If you are looking for production translation, use existing tools.

If you are interested in why translation works at all, this is for you.


---

License

MIT License (see below)


---

Final Note

OPi-NLP intentionally occupies a non-mainstream research space: low data, high structure, explicit failure visibility.

If that makes you uncomfortable, this project is doing its job.


---

LICENSE (MIT)

MIT License

Copyright (c) 2026 Oussama Basta

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


---

CODE OF CONDUCT & USAGE WARNING

READ THIS BEFORE USING OPi-NLP

1. Intent of This Project

OPi-NLP exists for research, education, and independent investigation.

It is not built for:

mass deployment

surveillance

behavioral manipulation

linguistic profiling

automated persuasion

corporate data extraction pipelines


If your use case involves scale, profit, monitoring, or control, stop here.


---

2. Non-Corporate Use Warning

While this software is MIT-licensed, the author explicitly states:

> This system is not designed, tested, or endorsed for corporate, governmental, military, or mass-surveillance usage.



Any such use:

violates the spirit of the project

removes contextual safeguards

and shifts responsibility entirely onto the deploying party


You are warned.


---

3. Known Failure Modes (Do Not Ignore)

OPi-NLP:

can invert negation

can hallucinate semantically related words

can repeat tokens indefinitely

can fail silently on questions


Do not use outputs as authoritative translations. Do not deploy without human oversight. Do not automate decisions based on its output.


---

4. Research Ethics

You agree not to:

misrepresent OPi-NLP as a general AI system

claim benchmark superiority dishonestly

conceal training constraints

present outputs without uncertainty disclaimers


If you publish results, state the data size.
If you demo results, show failures.


---

5. Responsibility Clause

You are responsible for:

downstream usage

legal compliance

ethical deployment

cultural and linguistic sensitivity


The author provides no guarantees and accepts no liability.


---

6. If You Disagree With This Section

That’s fine.

But then you are not the intended user.


---

Final Warning

OPi-NLP is a theory-revealing system, not a product.

Use it to learn something real —
or don’t use it at all.


