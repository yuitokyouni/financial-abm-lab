# proposal #2 — gcmg

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-15T06:12:30Z

## rationale

このスイープは、特にヘビーテールとボラティリティの関係を探ることを目指しています。Nを100に設定することで、エージェントの数を適度に保ちつつ、競争が激化し、参加者の行動が影響を与えるようになります。また、r_min_staticを0.03に設定することで、エージェントがより高い基準で参加し、結果として大きな価格変動を引き起こす可能性が高まります。

## params

```json
{
  "M": 4,
  "N": 100,
  "S": 3,
  "T_total": 3500,
  "T_win": 40,
  "r_min_static": 0.03
}
```

## predicted_fingerprint

```json
{
  "volatility": 50.0,
  "kurtosis": 15.0,
  "hill_tail_index": 8.0,
  "acf_ret_l1": 0.2,
  "acf_absret_mean": 0.1,
  "leverage": -0.02,
  "acf_absret_long": 0.06,
  "acf_absret_decay": 0.03,
  "agg_kurt_decay": 2.0
}
```

- predicted_novelty_distance: `4.5`
