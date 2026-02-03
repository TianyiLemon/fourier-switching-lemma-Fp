# Fourier-Analytic Switching Lemma over 𝔽ₚ

This repository contains the paper, talk slides, and verification code for:

**A Fourier-Analytic Switching Lemma over 𝔽ₚ and the AC⁰ Lower Bound for Generalized Parity**

*Yipin Wang* (yipinw2@illinois.edu)

## Abstract

We prove a switching lemma for constant-depth circuits over the alphabet 𝔽ₚ with generalized AND/OR gates, extending Tal's Fourier-analytic approach from the Boolean setting. The key new ingredient is a direct computation of the L₁ Fourier mass of AND/OR gates over 𝔽ₚ, which yields the lower bound in the Markov inequality argument without any conjectural input. As a consequence, we obtain that for any prime p, constant-depth circuits of sub-exponential size over 𝔽ₚ cannot compute **1**[∑ᵢ xᵢ ≡ 0 mod p].

## Main Results

### Switching Lemma (Theorem 1.1)
For any AND or OR gate f of fan-in K over 𝔽ₚ, under random restriction with survival probability q:

```
Pr[DT(f|ρ) ≥ s] ≤ (Cₚ · qK)^s
```

### AC⁰ Lower Bound (Corollary 1.2)
For any prime p, constant d, and ε > 0, circuits of depth d and size 2^(n^ε) over 𝔽ₚ cannot compute generalized parity.

### Key Technical Contribution
The Fourier transform of the generalized AND gate has an explicit product form:

```
AND_k(α) = (1/p^k) ∏ᵢ θ_{αᵢ}
```

where θₐ = p-1 if a=0, and θₐ = -1 if a≠0. This immediately gives L₁^{≥s}(AND_k) ≥ ((p-1)/p)^s.

## Repository Structure

```
├── README.md
├── LICENSE
├── paper/
│   ├── switching_lemma_Fp.tex    # LaTeX source
│   └── switching_lemma_Fp.pdf    # Compiled paper (8 pages)
├── talk/
│   ├── switching_lemma_talk.tex  # Beamer slides source  
│   └── switching_lemma_talk.pdf  # Compiled slides (17 slides)
└── code/
    └── verify_claims.py          # Verifies all mathematical claims
```

## Building

### Paper
```bash
cd paper
pdflatex switching_lemma_Fp.tex
pdflatex switching_lemma_Fp.tex  # twice for references
```

### Talk
```bash
cd talk
pdflatex switching_lemma_talk.tex
pdflatex switching_lemma_talk.tex
```

### Verification Code
```bash
cd code
python3 verify_claims.py
```

## Key Insights

1. **No γₚ penalty**: Unlike our initial conjecture, the switching lemma has the same form as the Boolean case—no prime-dependent penalty factor.

2. **AND/OR structure is key**: The proof works because restricted AND/OR gates remain AND/OR gates (or become constant). This avoids the DT–Fourier degree gap that affects generic functions.

3. **The gap exists even for p=2**: We discovered that DT(f) > fdeg(f) is possible even over 𝔽₂, not just for p > 2. But AND/OR gates always satisfy DT = fdeg.

## Acknowledgements

- Makrand Sinha for his lectures on Fourier analysis over 𝔽₂
- My parents for their constant help and support over the years

## License

MIT License - see LICENSE file.

## Citation

```bibtex
@article{wang2026fourier,
  title={A Fourier-Analytic Switching Lemma over $\mathbb{F}_p$ 
         and the AC$^0$ Lower Bound for Generalized Parity},
  author={Wang, Yipin},
  year={2026}
}
```
