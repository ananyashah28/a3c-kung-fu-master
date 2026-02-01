# A3C for Kung Fu Master

## Environment: KungFuMaster

This environment is part of the Atari environments using Gymnasium.

### Make Environment
```python
gymnasium.make("ALE/KungFuMaster-v5")
```

### Spaces
- **Action Space**: Discrete(14)
- **Observation Space**: Box(0, 255, (210, 160, 3), uint8)

### Description
You are a Kung-Fu Master fighting your way through the Evil Wizard's temple. Your goal is to rescue Princess Victoria, defeating various enemies along the way.

### Actions
KungFuMaster has 14 possible actions:

| Value | Meaning |
|-------|---------|
| 0 | NOOP |
| 1 | UP |
| 2 | RIGHT |
| 3 | LEFT |
| 4 | DOWN |
| 5 | DOWNRIGHT |
| 6 | DOWNLEFT |
| 7 | RIGHTFIRE |
| 8 | LEFTFIRE |
| 9 | DOWNFIRE |
| 10 | UPRIGHTFIRE |
| 11 | UPLEFTFIRE |
| 12 | DOWNRIGHTFIRE |
| 13 | DOWNLEFTFIRE |

### Observations
Three possible observation types:
- `obs_type="rgb"` → Box(0, 255, (210, 160, 3), np.uint8)
- `obs_type="ram"` → Box(0, 255, (128,), np.uint8)  
- `obs_type="grayscale"` → Box(0, 255, (210, 160), np.uint8)

### Environment Variants

| Env-id | obs_type | frameskip | repeat_action_probability |
|--------|----------|-----------|---------------------------|
| KungFuMaster-v0 | rgb | (2, 5) | 0.25 |
| KungFuMasterNoFrameskip-v0 | rgb | 1 | 0.25 |
| KungFuMaster-v4 | rgb | (2, 5) | 0.00 |
| KungFuMasterNoFrameskip-v4 | rgb | 1 | 0.00 |
| ALE/KungFuMaster-v5 | rgb | 4 | 0.25 |

### Difficulty and Modes
- **Available Modes**: [0] (Default: 0)
- **Available Difficulties**: [0] (Default: 0)