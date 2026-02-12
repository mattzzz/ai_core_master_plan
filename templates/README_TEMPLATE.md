# Project Title

## Goal
What this project proves (1–2 sentences).

## Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Run
Training:
```bash
python train.py --config configs/default.yaml
```

Evaluation:
```bash
python eval.py --checkpoint outputs/model.pt
```

## Results
- Metric table
- Key curves (loss, reward, latency)
- Notes: what worked, what didn’t

## Failure Modes
- Common errors
- Data issues
- Instability notes

## Next Steps
- Ablations
- Improvements
- Scaling ideas
