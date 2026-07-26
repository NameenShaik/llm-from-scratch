# LLM From Scratch

Building a GPT-style large language model from the ground up — implementing each component myself instead of relying on a pre-built library to do the work end-to-end.

## Learning references

This project follows:
- **Book:** *Build a Large Language Model (From Scratch)* by Sebastian Raschka
- **Video series:** [Vizuara](https://www.youtube.com/@vizuara) on YouTube

Concepts and structure are learned from these two sources; the code in this repo is my own implementation written while working through them.

## Progress

- [x] **Tokenizer** — text → tokens → vocabulary → token IDs, custom handling for unknown/out-of-vocabulary words, and a comparison against tiktoken's production BPE tokenizer
- [x] Positional embeddings
- [ ] Self-attention / multi-head attention
- [ ] Transformer block (attention + feed-forward + layer norm)
- [ ] Full GPT architecture assembly
- [ ] Training loop
- [ ] Text generation / sampling

## Repo structure

```
LLM.py                                     → tokenizer implementation
the verdict.txt                            → sample text used for tokenizer testing
learning-notes/                            → personal notes taken while following the Vizuara video series
  Data_Loader_Input_Output_Pairs.ipynb      (reference material, not original implementation)
```

## Notes

`learning-notes/` contains notes and code taken while working through the Vizuara YouTube series — kept for personal reference, not presented as original work. `LLM.py` is my own implementation.

## Status

Actively in progress — updated as each new component (attention, training, generation) is completed.
