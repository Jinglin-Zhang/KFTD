# KFTD: Koopman-Fourier Time-Differentiable Network Quick Start Guide
KFTD is a continuous-time two-stage model for ocean spatiotemporal forecasting. It decouples interpolation and forecasting processes, integrates Koopman operators and Fourier analysis to achieve efficient and physically consistent predictions. Below is an optimized guide for environment configuration and training workflows, balancing conciseness and practicality.

## Environment Setup
We recommend installing KFTD in a virtual environment, prioritizing GPU-compatible PyTorch installation (if GPU acceleration is required).

### Prerequisites
- Python 3.8+
- PyTorch 1.18+ (match CUDA version, refer to [PyTorch Official Installation Guide](https://pytorch.org/get-started/locally/))
- Other dependencies are automatically installed via the installation command

### Installation Steps
1. Create and activate a virtual environment (optional but recommended)
```bash
# Conda virtual environment
conda create -n kftd_env python=3.10
conda activate kftd_env

# Or Python built-in virtual environment
python3 -m venv kftd_env
source kftd_env/bin/activate  # Linux/Mac
kftd_env\Scripts\activate     # Windows
```

2. Install KFTD and training dependencies
```bash
# Install from source (including training dependencies)
python3 -m pip install .[train]
```

## Model Training
KFTD training is divided into two stages: first train the Interpolator network, then train the Forecaster network. The commands below cover all supported ocean datasets and can be run directly by copying.

### Stage 1: Train the Interpolator Network
The interpolator network generates intermediate states at arbitrary time steps, providing high-fidelity inputs for subsequent forecasting.
```bash
# 1. SSHG Dataset (Sea Surface Height)
python run.py experiment=zos_interpolation

# 2. SWPT10M Dataset (10m Potential Temperature)
python run.py experiment=thedao_deepth0409_interpolation

# 3. SWPT50M Dataset (50m Potential Temperature)
python run.py experiment=thedao_deepth5576_interpolation

# 4. SST Dataset (Sea Surface Temperature, OISSTv2)
python run.py experiment=oisst_pacific_interpolation
```

### Stage 2: Train the Forecaster Network
Based on the pre-trained interpolator network, train the forecaster network to output ocean states at the target time step.
```bash
# 1. SSHG Dataset (Sea Surface Height)
python run.py experiment=zos_forecaster

# 2. SWPT10M Dataset (10m Potential Temperature)
python run.py experiment=thedao_deepth0409_forecaster

# 3. SWPT50M Dataset (50m Potential Temperature)
python run.py experiment=thedao_deepth5576_forecaster

# 4. SST Dataset (Sea Surface Temperature, OISSTv2)
python run.py experiment=oisst_pacific_forecaster
```

