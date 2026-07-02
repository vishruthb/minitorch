# minitorch

A self-contained toy implementation of PyTorch in pure Python.

## training

#### `run_tensor.py`

| Dataset | Epochs | Hidden | Learning Rate | Final Loss | Correct | Time/Epoch (secs) |
|---|---:|---:|---:|---:|---:|---:|
| Simple | 500 | 10 | 0.5 | 5.25 | 46/50 | 0.090 |
| Diag | 500 | 10 | 0.5 | 21.98 | 42/50 | 0.082 |
| Split | 500 | 10 | 0.5 | 9.52 | 46/50 | 0.098 |
| Xor | 500 | 10 | 0.5 | 27.85 | 36/50 | 0.093 |
| Circle | 500 | 10 | 0.5 | 10.70 | 46/50 | 0.090 |