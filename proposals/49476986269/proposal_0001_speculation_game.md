# proposal #1 — speculation_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-15T06:12:30Z

## rationale

このパラメータスイープは、特にボラティリティと尖度を高め、ヘビーテールを形成することを目指しています。Nを300に設定することで、エージェントの数を増やし、集団行動による影響を強めます。また、Mを4にすることで、戦略の多様性を高め、価格変動のダイナミクスを複雑にします。これにより、クラスタリング効果が強まり、ボラティリティと尖度が増加することが期待されます。

## params

```json
{
  "B": 8,
  "C": 2.5,
  "M": 4,
  "N": 300,
  "S": 3,
  "T": 2250
}
```

## predicted_fingerprint

```json
{
  "volatility": 25.0,
  "kurtosis": 10.0,
  "hill_tail_index": 7.0,
  "acf_ret_l1": 0.1,
  "acf_absret_mean": 0.15,
  "leverage": 0.01,
  "acf_absret_long": 0.05,
  "acf_absret_decay": 0.02,
  "agg_kurt_decay": 1.5
}
```

- predicted_novelty_distance: `4.0`
