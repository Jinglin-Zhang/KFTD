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

## Data Configuration
Before training the model, you need to configure the data path to point to your local data storage.

### Data Path Configuration
Data paths can be configured in two ways:

1. **Edit the specific dataset configuration file**:
   Each dataset has its own configuration file in `src/configs/datamodule/` directory. You can modify the `data_dir` parameter in the corresponding YAML file:
   
   ```bash
   # For OISSTv2 dataset
   nano src/configs/datamodule/oisst.yaml
   # Uncomment and modify the data_dir line
   data_dir: "/path/to/your/oisstv2/data"
   
   # For SSHG dataset
   nano src/configs/datamodule/zos.yaml
   # Uncomment and modify the data_dir line
   data_dir: "/path/to/your/zos/data"
   
   # For physical systems dataset
   nano src/configs/datamodule/physical_systems.yaml
   # Uncomment and modify the data_dir line
   data_dir: "/path/to/your/physical-systems/data"
   ```

2. **Use command-line override**:
   ```bash
   # Specify data path when running training command
   python run.py experiment=oisst_pacific_interpolation datamodule.data_dir="/path/to/your/data"
   ```

### Default Data Path
By default, data paths are inherited from `src/configs/datamodule/_base_data_config.yaml`, which sets the default path to `/root/autodl-tmp/oisstv2`.

### Data Placement
You can place your data in any directory structure, as long as you correctly set the `data_dir` parameter in the corresponding dataset configuration file. The data modules will directly use the path specified in `data_dir` to locate the data files.

Each dataset requires its own configuration in the corresponding YAML file under `src/configs/datamodule/`.

### Boxes Configuration
For datasets that are divided into geographical subregions (like OISSTv2), you can specify which subregions (boxes) to use for training, validation, and prediction. Boxes are geographical subregions of the ocean divided into regular grids. Each box corresponds to a separate data file named.
#### How to Configure Boxes
Boxes are configured in the experiment configuration files. You can set the boxes in the following files:
`src/configs/experiment/oisst_pacific.yaml`
`src/configs/experiment/thedao_deepth0409.yaml`
`src/configs/experiment/zos.yaml`
You can add new data by creating a new experiment configuration file following the same format. For example, to add a new dataset with specific boxes.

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

