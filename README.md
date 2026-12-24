# QuantCrypto — Стратегии и исходный код

В этом файле собрано описание и **точный исходный код** всех четырёх торговых стратегий, используемых в сервисе, а также общих индикаторов и фильтра старшего тренда `4h EMA 200`.

## Содержание

1. [Параметры стратегий по умолчанию](#1-параметры-стратегий-по-умолчанию)


---

## 1. Параметры стратегий по умолчанию

```ts
// src/App.tsx
const DEFAULT_STRATEGY_CONFIG: RsiBbStrategyConfig = {
  enabled: true,
  rsiPeriod: 14,
  rsiOversold: 30,
  rsiOverbought: 70,
  bbPeriod: 20,
  bbStdDev: 2.0,
  requireStrictTouch: false,
  requireReversalCandle: true,
  use4hTrendFilter: false,
  cooldownBars: 4,
};

const DEFAULT_BJ_CONFIG: BjBotConfig = {
  enabled: true,
  longTrades: true,
  shortTrades: true,
  useLimit: true,
  trailStop: false,
  flip: false,
  rnr: 1.0,
  riskM: 1.0,
  swingLookback: 5,
  atrLen: 14,
  trailStopSize: 1.0,
  trailSource: 'High/Low',
  rrExit: 0.0,
  maType1: 'EMA',
  maLength1: 21,
  maType2: 'EMA',
  maLength2: 50,
  drawEntry: false,
  exitLvl: true,
  use4hTrendFilter: true,
  useFlatFilter: true,
  minBbWidth: 1.5,
};

// src/math/keaAlpha.ts
export const DEFAULT_KEA_CONFIG: KeaConfig = {
  enabled: true,
  erPeriod: 20,
  vwapPeriod: 48,
  erImpulseThreshold: 0.25,
  erRevertThreshold: 0.20,
  zScoreEntry: 2.0,
  atrStopMult: 1.6,
  trailAfterR: 0.65,
  use4hTrendFilter: true,
  enableImpulseMode: true,
  enableRevertMode: true,
};

// src/math/supertrend.ts
export const DEFAULT_SUPERTREND_CONFIG: SuperTrendConfig = {
  enabled: true,
  periods: 10,
  multiplier: 3.0,
  changeAtr: true,
  highlighting: true,
  barColoring: false,
  use4hTrendFilter: false,
};
```

---
