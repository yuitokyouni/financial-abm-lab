# proposal #3 — franke_westerhoff

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-21T18:41:06Z

## rationale

この提案は、特に群集行動とヘビーテールの生成に焦点を当てています。α_wを高めることで、富の分配がより動的になり、ボラティリティが増加します。これにより、価格の急変動が発生しやすくなり、ヘビーテールの特性が強調されます。

## params

```json
{
  "alpha_w": 2.0,
  "chi": 1.0,
  "n_steps": 3000,
  "noise_scale": 0.01,
  "phi": 0.15
}
```

## predicted_fingerprint

```json
{
  "volatility": 22.0,
  "kurtosis": 13.0,
  "hill_tail_index": 4.0,
  "acf_ret_l1": 0.06,
  "acf_absret_mean": 0.07,
  "leverage": 0.02,
  "acf_absret_long": 0.04,
  "acf_absret_decay": 0.02,
  "agg_kurt_decay": 1.6
}
```

- predicted_novelty_distance: `5.0`
