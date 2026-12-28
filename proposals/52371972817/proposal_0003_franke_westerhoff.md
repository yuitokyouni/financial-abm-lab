# proposal #3 — franke_westerhoff

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-28T19:49:23Z

## rationale

この提案は、franke_westerhoff モデルの挙動を探るためのもので、特に群集行動の影響を強調することを目指しています。alpha_wを高めることで、エージェント間の影響を増強し、ボラティリティとクルトシスの新たなパターンを引き出すと期待しています。

## params

```json
{
  "alpha_w": 2.0,
  "chi": 1.5,
  "n_steps": 2500,
  "noise_scale": 0.01,
  "phi": 0.2
}
```

## predicted_fingerprint

```json
{
  "volatility": 15.0,
  "kurtosis": 10.0,
  "hill_tail_index": 18.0,
  "acf_ret_l1": 0.05,
  "acf_absret_mean": 0.03,
  "leverage": 0.01,
  "acf_absret_long": 0.02,
  "acf_absret_decay": -0.01,
  "agg_kurt_decay": 0.6
}
```

- predicted_novelty_distance: `3.7`
