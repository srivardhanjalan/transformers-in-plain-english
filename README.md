# Transformers, from the ground up

An interactive, single-file course on how transformers (the tech behind ChatGPT, Claude, Kimi and friends) actually work. No math required. Every big idea has a clickable demo, and the whole thing reads bottom-up: each concept only uses ideas already explained.

**transformers, in plain english.**

**Live course: [srivardhanjalan.github.io/transformers-in-plain-english](https://srivardhanjalan.github.io/transformers-in-plain-english/)**

## What's inside

One self-contained `index.html`. No build step, no dependencies, no server. Open it in a browser and scroll.

22 modules plus a recap and a 10-question quiz, in six parts:

1. **The pieces**: tokens, embeddings, attention, the Q/K/V soft lookup (with the full math animated on a worked example), multi-head attention, the feed-forward block, stacking layers.
2. **How it actually runs**: causal (backward-only) attention, what a one-token change recomputes, why it's matrix multiplication rather than a loop, how word order enters (positional encoding), the n² bottleneck, the KV cache and prefix caching, and why context windows exist.
3. **Families and economics**: decoders vs BERT, Mixture-of-Experts, why some models cost 10x less to run, what open weights mean for privacy.
4. **Putting it together**: the generation loop (last vector, score the dictionary, pick, append, repeat), temperature, why models hallucinate, and a full animated end-to-end pipeline.
5. **Where the numbers come from**: training (guess, check, nudge, billions of times) and post-training (instruction tuning and RLHF: from autocomplete to assistant).
6. **What's next**: a map of the genuinely optional depth (RAG, agents, fine-tuning, distillation, quantization, evaluation, reasoning models), then the quiz.

## Highlights

- The attention math computed live: dot products, softmax weights, and the value blend on the "it → animal" example.
- A word-order toggle that shows attention is order-blind until the position signal is mixed in.
- An animated pipeline that plays a real prompt through tokenize, embed, attend, refine, predict, append, and loop.
- A pick-the-better-answer widget that shows how RLHF turns your preference into a training signal.
- Light (creme) and dark (deep teal) themes; accent colors validated for colorblind safety and contrast in both.

## Extras

`attention-math.html` is an earlier standalone version of the attention-math animation, kept for reference.

## How this was made

Built in conversation with Claude: every module started as a question ("but where does the guess actually happen?", "how does it know word order if it's all parallel?") and the answers were turned into interactive explanations, then reviewed for gaps until the core story was complete.

## License

MIT. See [LICENSE](LICENSE).
