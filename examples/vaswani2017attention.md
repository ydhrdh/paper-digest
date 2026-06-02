<!-- Worked example produced by paper-digest from https://arxiv.org/abs/1706.03762 -->

## vaswani2017attention — Attention Is All You Need

| | |
|---|---|
| **Title** | Attention Is All You Need |
| **Authors** | Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin |
| **Year / Venue** | 2017 · NeurIPS |
| **Source** | https://arxiv.org/abs/1706.03762 |
| **Tags** | `nlp` `transformer` `attention` |

**核心句 (Core, 双语):** A sequence transduction model based solely on attention, dispensing with recurrence and convolutions entirely. / 一种完全基于注意力机制、彻底摒弃循环与卷积的序列转换模型。

### Research question
Can a model achieve state-of-the-art sequence transduction (e.g. machine translation)
using attention alone, without recurrent or convolutional layers — and train faster?

### Method
- Encoder–decoder built from stacked **multi-head self-attention** + position-wise
  feed-forward layers.
- Positional encodings inject order information (no recurrence).
- Trained on WMT 2014 EN→DE and EN→FR.

### Key results
- 28.4 BLEU on WMT 2014 EN→DE, a new single-model state of the art (§6.1).
- 41.8 BLEU on EN→FR after 3.5 days on 8 GPUs — a fraction of prior training cost.
- Generalizes to English constituency parsing.

### Limitations
- Self-attention is O(n²) in sequence length; long sequences are costly.
- Evaluated mainly on translation; broader generality argued, not exhaustively shown.

### Quotable lines
> "We propose a new simple network architecture, the Transformer, based solely on attention mechanisms, dispensing with recurrence and convolutions entirely." — Abstract

---
