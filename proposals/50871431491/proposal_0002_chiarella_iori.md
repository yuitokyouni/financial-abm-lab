# proposal #2 — chiarella_iori

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-21T18:41:06Z

## rationale

このパラメータ設定は、特にボラティリティクラスタリングとヘビーテール特性を強調することを意図しています。ファンダメンタリストとチャーチストの影響を強化することで、価格の急変動を生み出しやすくします。これにより、ボラティリティが高まり、リターンの分布にヘビーテールが現れる可能性が高くなります。

## params

```json
{
  "alpha_chart": 0.3,
  "alpha_fund": 0.4,
  "alpha_noise": 0.2,
  "chart_strength": 0.8,
  "fund_speed": 0.05,
  "n_steps": 2500,
  "noise_scale": 0.015
}
```

## predicted_fingerprint

```json
{
  "volatility": 25.0,
  "kurtosis": 14.0,
  "hill_tail_index": 5.0,
  "acf_ret_l1": 0.07,
  "acf_absret_mean": 0.06,
  "leverage": 0.01,
  "acf_absret_long": 0.03,
  "acf_absret_decay": 0.02,
  "agg_kurt_decay": 1.8
}
```

- predicted_novelty_distance: `4.5`
