# proposal #3 — chiarella_iori

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-15T06:12:30Z

## rationale

このスイープは、ボラティリティと尖度を高めることを目指しています。特に、ファンダメンタルストレーダーの影響を強化するために、alpha_fundを0.4に設定し、ファンドのスピードを上げることで、価格の安定性を減少させ、価格変動を増加させることを狙います。また、チャーチストの強度を0.7に設定することで、トレンドの影響を強化し、価格の急変を引き起こす可能性を高めます。

## params

```json
{
  "alpha_chart": 0.3,
  "alpha_fund": 0.4,
  "alpha_noise": 0.2,
  "chart_strength": 0.7,
  "fund_speed": 0.08,
  "n_steps": 2500,
  "noise_scale": 0.015
}
```

## predicted_fingerprint

```json
{
  "volatility": 30.0,
  "kurtosis": 8.0,
  "hill_tail_index": 6.0,
  "acf_ret_l1": 0.1,
  "acf_absret_mean": 0.14,
  "leverage": 0.0,
  "acf_absret_long": 0.07,
  "acf_absret_decay": 0.05,
  "agg_kurt_decay": 1.6
}
```

- predicted_novelty_distance: `4.1`
