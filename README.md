# GAN-Based Detection of AI-Generated Cyber Attacks for Space and Defence Networks

Research project exploring whether a Generative Adversarial Network can both synthesize realistic AI-generated cyberattack traffic and detect it — built to address the scarcity of real-world AI-generated attack data in high-security network environments.

## Overview

Space and defence communication networks (satellite links, ground control stations, command-and-control systems) are increasingly targeted by AI-driven, adaptive attacks that mimic legitimate traffic and evade traditional signature-based Intrusion Detection Systems (IDS). A core obstacle to building better detectors is that labeled datasets of *real* AI-generated attacks are extremely scarce, especially in classified or security-critical settings.

This project addresses that gap with a GAN-based framework where the **generator** learns the distribution of malicious network traffic and produces realistic synthetic attack samples, while the **discriminator** doubles as the actual detection engine — learning to separate real and synthetic malicious traffic from benign traffic without relying on hand-crafted signatures. Random Forest and LSTM models were trained alongside it purely for comparative evaluation.

## Key Contributions

- A GAN-based detection framework for identifying AI-generated cyberattacks, where detection is embedded directly in the discriminator rather than bolted on afterward
- A synthetic-attack augmentation pipeline that addresses dataset scarcity and class imbalance in the TII-SSRC-23 dataset
- Empirical comparison against Random Forest and LSTM baselines to evaluate robustness against adaptive, unseen attack patterns

## Dataset

**TII-SSRC-23** — a network traffic dataset covering a wide range of traffic types and attack subtypes (DoS variants, Mirai botnet activity, brute-force attempts, information gathering, and more), with a significant class imbalance that required correction before training.

## Methodology

**1. Preprocessing** — missing-value handling, categorical encoding, standard scaling, correlation-based feature pruning, stratified random undersampling to correct class imbalance, and PCA for dimensionality reduction.

**2. GAN architecture** — a Generator that learns malicious traffic distributions from real attack samples and produces synthetic attacks, and a Discriminator that classifies traffic as real vs. synthetic / benign vs. malicious. Trained adversarially for 2,000 epochs, with loss curves tracked for both networks to confirm stable convergence.

**3. Feature-guided training** — feature importance scores from an initial Random Forest model were used to steer the GAN toward learning meaningful traffic structure instead of noise, improving the realism of generated samples.

**4. Comparative baselines** — a Random Forest classifier (chosen for its resistance to overfitting) and an LSTM model (chosen to capture temporal/sequential patterns in traffic) were evaluated on the same preprocessed data for context against the GAN discriminator.

**5. Evaluation** — accuracy, precision, recall, F1-score, and confusion matrices, with additional statistical checks (mean feature-value comparison between real and GAN-generated samples) to verify the synthetic data was realistic rather than degenerate.

## Results

| Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) |
|---|---|---|---|---|
| Random Forest | 1.00 | 1.00 | 1.00 | 1.00 |
| LSTM | 0.999 | 0.99 | 0.87 | 0.92 |

Random Forest reached near-perfect classification on the preprocessed dataset, driven by a small set of highly informative flow-level and protocol-related features. The LSTM model showed strong overall accuracy but a lower recall (0.74) specifically on the minority attack class — indicating it caught temporal/sequential patterns well but was comparatively less sensitive to rare attack subtypes than Random Forest.

Mean feature-value comparisons between real and GAN-generated traffic showed close alignment, indicating the generator learned realistic attack structure rather than producing degenerate or trivially-distinguishable samples — the actual precondition for the discriminator's detection results to mean anything.

## Repository Structure

```
├── README.md
├── notebooks/
│   └── gan_ids_research.ipynb       # exported Colab notebook, full code + outputs
├── docs/
│   └── gans_in_space.pdf   # full paper / write-up
└── LICENSE
```



Open `notebooks/gan_ids_research.ipynb` in Jupyter or Colab to reproduce preprocessing, GAN training, and evaluation end-to-end.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1xvvZl44a_q0BQdliNOU0e8GF7ysZNyZB)

## Limitations & Future Work

- Evaluated on a single dataset (TII-SSRC-23); generalization to other network environments and live space/defence traffic is untested
- Real-time deployment feasibility has not yet been assessed
- Model interpretability and scalability for operational, mission-critical use remain open problems for future work

## Authors

Dr. Umamaheswari D, Sangavi S, Suha N — Department of Computer Science, Christ (Deemed to be University), Bangalore

## License

MIT (or your preferred license — swap this line for the license you actually choose)
