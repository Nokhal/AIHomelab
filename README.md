# AI Homelab

A personal home lab project for running a local version of DeepSeek on Windows.

## Overview

This project enables you to run DeepSeek-V4.1-Flash locally on your Windows machine, providing a self-hosted AI model without relying on cloud services. The setup includes all necessary tools and dependencies to get the model running efficiently on local hardware.

## Getting Started

### Prerequisites

The following tools and software are required to run DeepSeek locally on Windows:

- **Git** - Version control system
  - Download: https://git-scm.com/download/win
  
- **Python** - Version 3.10 or higher
  - Download: https://www.python.org/downloads/
  - Recommended: Python 3.11 or 3.12
  
- **Git LFS (Large File Storage)** - Required for downloading large model files
  - Download: https://git-lfs.github.com/
  - Also available via: `winget install git-lfs`
  
- **CUDA Toolkit** (optional but recommended for GPU acceleration)
  - Download: https://developer.nvidia.com/cuda-downloads
  - Required for NVIDIA GPU support
  
- **cuDNN** (optional, required for GPU support)
  - Download: https://developer.nvidia.com/cudnn
  - Requires NVIDIA developer account

### ⚠️ Storage Requirements & Warning

**Important:** This project requires significant storage space and **must be installed on an SSD with at least 50-100 GB of free space**.

**SSD Usage Warning:** DeepSeek model files are large (20-100GB+) and agent usage will generate numerous small write operations. This can:
- Cause significant wear on SSDs, potentially reducing their lifespan
- Impact system performance if storage is fragmented
- Slow down model inference with I/O bottlenecks

**Recommendation:** Use an SSD with TLC or QLC NAND, monitor free space regularly, and consider enabling TRIM operations for optimal performance.

### Installation

#### Step 1: Install Prerequisites

The easiest way to install all prerequisites is using Windows Package Manager (winget). Run the following commands in PowerShell or Command Prompt:

```powershell
winget install git-xet
winget install Python.Python.3.12
winget install git-lfs
winget install NVIDIA.CUDA
```

Alternatively, install each tool individually:

```bash
# Install Git
winget install Git.Git

# Install Python
winget install Python.Python.3.12

# Install Git LFS
winget install git-lfs

# Install CUDA Toolkit (for GPU support)
winget install NVIDIA.CUDA
```

#### Step 2: Download the Model

You have two options to download the DeepSeek model:

**Option A: Using Git LFS (Recommended)**

```bash
# Clone the model from Hugging Face
git clone https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored
cd DeepSeek-V4.1-Flash-1214-Uncensored

# Download all Git LFS files (the actual model weights)
git lfs install
git lfs pull
```

**Option B: Using Python CLI**

```bash
# Install Hugging Face hub library
pip install huggingface_hub

# Download the model with a one-liner
python -c "from huggingface_hub import snapshot_download; snapshot_download(repo_id='OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored', local_dir='./deepseek_model'); print('Model downloaded successfully!')"
```

#### Step 3: Set Up Python Environment

```bash
# Create Python virtual environment
python -m venv venv
.\venv\Scripts\activate

# Install required Python packages
pip install -r requirements.txt
```

### Running DeepSeek Locally

Activate your virtual environment and run the model:

```bash
# Activate your virtual environment
.\venv\Scripts\activate

# Run the model
python main.py
```

**For GPU acceleration with CUDA:**

First, install PyTorch with CUDA support:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Then run with GPU:

```bash
python main.py --gpu
```

## Project Structure

```
AIHomelab/
├── README.md
├── requirements.txt          # Python dependencies
├── main.py                   # Main script to run DeepSeek
├── config/                   # Configuration files
│   └── model_config.yaml
├── models/                   # Local model files (downloaded)
└── scripts/                  # Utility scripts
```

## Usage

### Basic Usage

Start a chat session with the local DeepSeek model:

```bash
python main.py
```

### Advanced Options

```bash
# Use GPU acceleration
python main.py --gpu

# Specify model parameters
python main.py --max-tokens 2048 --temperature 0.7

# Run with custom configuration
python main.py --config config/model_config.yaml
```

### Model Information

**Model:** DeepSeek-V4.1-Flash-1214-Uncensored
- **Source:** https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored
- **Size:** Approximately 20-100 GB (depending on quantization)
- **Performance:** Optimized for inference on consumer hardware

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

This project uses DeepSeek model weights which are subject to their own license terms. Please review the model's license at https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored before use.

## Resources

- **DeepSeek Model:** https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored
- **Hugging Face Documentation:** https://huggingface.co/docs
- **PyTorch Installation:** https://pytorch.org/get-started/locally/
- **CUDA Installation:** https://developer.nvidia.com/cuda-downloads
- **Git LFS:** https://git-lfs.github.com/

## Troubleshooting

### Out of Memory Errors

- Reduce the `--max-tokens` parameter
- Use GPU acceleration with the `--gpu` flag
- Ensure no other heavy applications are running

### Slow Performance

- Check SSD free space (maintain at least 20% free)
- Verify GPU drivers are up to date
- Monitor CPU and GPU usage during inference
