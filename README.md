# MAD

## Environment

- Python 3.10.14
- PyTorch 2.3.0
- CUDA 12.1 (for GPU execution)
- Transformers 4.41.2
- NumPy 1.26.4, SciPy 1.14.1, scikit-learn, tqdm

Run the following commands in the directory containing `train.py` and `environment.yml`:

```powershell
conda env create -f environment.yml
conda activate torch2.3
python -m pip install scikit-learn
```

## Running the Model

```powershell
# MOSI
python train.py --data mosi --model MAD --name mad_mosi
```

Example with custom training parameters:

```powershell
python train.py --data mosi --model MAD --name mad_mosi --n_epoch 100 --learning_rate 0.0001 --hidden_size 128 --dropout 0.5
```
