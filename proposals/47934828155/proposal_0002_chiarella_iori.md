# proposal #2 — chiarella_iori

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-07T22:33:14Z

## rationale

このスイープは、chiarella_iori モデルにおけるファンダメンタリストとチャーチストの影響を強化し、ボラティリティを高めることを目指しています。特に、alpha_fundを0.5に、chart_strengthを0.9に設定することで、エージェントの市場への影響力が増し、価格変動が大きくなることが期待されます。この設定は、価格発見プロセスの複雑さを増加させ、新たな市場のダイナミクスを探索するための重要な手段となります。

## params

```json
{
  "alpha_chart": 0.4,
  "alpha_fund": 0.5,
  "alpha_noise": 0.2,
  "chart_strength": 0.9,
  "fund_speed": 0.05,
  "n_steps": 2800,
  "noise_scale": 0.015
}
```

## predicted_fingerprint

```json
{
  "volatility": 35.0,
  "kurtosis": 10.0,
  "hill_tail_index": 5.2,
  "acf_ret_l1": 0.03,
  "acf_absret_mean": 0.12,
  "leverage": 0.01,
  "acf_absret_long": 0.04,
  "acf_absret_decay": -0.008,
  "agg_kurt_decay": 1.5
}
```

- predicted_novelty_distance: `4.3`
