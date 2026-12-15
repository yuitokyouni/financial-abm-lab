# proposal #4 — franke_westerhoff

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-15T06:12:30Z

## rationale

このスイープは、群集行動の影響を強調し、特にボラティリティとヘビーテールの特性を探求します。alpha_wを2.0に設定することで、富の分配が市場挙動に与える影響を強め、群集行動の結果としての価格変動を引き起こす可能性が高まります。また、phiとchiの適度な設定により、ファンダメンタルズとチャーチストの相互作用が強化され、興味深い市場のダイナミクスを生成することが期待されます。

## params

```json
{
  "alpha_w": 2.0,
  "chi": 1.5,
  "n_steps": 2500,
  "noise_scale": 0.01,
  "phi": 0.15
}
```

## predicted_fingerprint

```json
{
  "volatility": 28.0,
  "kurtosis": 9.0,
  "hill_tail_index": 7.5,
  "acf_ret_l1": 0.12,
  "acf_absret_mean": 0.1,
  "leverage": 0.02,
  "acf_absret_long": 0.06,
  "acf_absret_decay": 0.04,
  "agg_kurt_decay": 1.9
}
```

- predicted_novelty_distance: `4.3`
