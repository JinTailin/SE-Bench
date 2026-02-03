# SE-Bench: Execution Guide
This document provides a complete, step-by-step guide to running SE-Bench, covering environment setup, model rollout (inference), and result evaluation.

## 1. Environment Setup
First, create and activate a dedicated Conda environment, then install the required dependencies for the project.

### Prerequisites
- Conda (Anaconda/Miniconda) installed
- Docker (required for evaluation sandbox)

### Installation Steps
```bash
# Create a Conda environment named "se-bench" with Python 3.12
conda create -n se-bench python==3.12 -y

# Activate the Conda environment
conda activate se-bench

# Navigate to the SE-Bench project root directory
cd SE-Bench

# Install all required dependencies
pip install -r requirements.txt
```

## 2. Model Rollout (Inference)
Two inference modes are supported: with or without API documentation. You can use locally deployed models (via vLLM/SGLang) or OpenAI-compatible models (with API credentials).

### 2.1 Rollout Without API Documentation
Run the `query_only.py` script to perform inference using only the query content:
```bash
cd src
python query_only.py \
 --num_workers 1 \
 --input_path ../datasets/single_test.jsonl \
 --output_path ../rollout_results/query_only.jsonl \
 --model_name Qwen3-8B \
 --host localhost \
 --ports 8800 \
 --sample_count 1 \
 --temperature 0.6 \
 --max_length 8192
```

### 2.2 Rollout With API Documentation
Run the `query_doc.py` script to perform inference with API documentation (requires specifying the document path):
```bash
cd src
python query_doc.py \
 --num_workers 1 \
 --input_path ../datasets/single_test.jsonl \
 --output_path ../rollout_results/query_doc.jsonl \
 --doc_path ../random_numpy_package_bk/results/all.jsonl \
 --model_name Qwen3-8B \
 --host localhost \
 --ports 8800 \
 --sample_count 1 \
 --temperature 0.6 \
 --max_length 8192
```

### Key Parameter Explanation
| Parameter       | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `--num_workers` | Number of parallel worker processes (adjust based on hardware)              |
| `--input_path`  | Path to input test dataset (JSONL format)                                   |
| `--output_path` | Path to save rollout (inference) results                                    |
| `--doc_path`    | Path to API documentation (required only for `query_doc.py`)                |
| `--model_name`  | Name of the model to use (e.g., Qwen3-8B, GPT-4)                           |
| `--host`        | Host address of locally deployed models (vLLM/SGLang)                       |
| `--ports`       | Port(s) of locally deployed models (vLLM/SGLang)                            |
| `--base_url`    | Base URL for OpenAI-compatible APIs (required for OpenAI models)            |
| `--api_key`     | API key for OpenAI-compatible models (required for OpenAI models)           |
| `--sample_count`| Number of samples to generate per input                                     |
| `--temperature` | Sampling temperature (higher values = more random outputs)                  |
| `--max_length`  | Maximum length of generated text by the model                               |

## 3. Result Evaluation
The evaluation phase requires building a Docker sandbox for safe code execution, followed by filtering correct inference trajectories.

### 3.1 Build Docker Sandbox
The sandbox provides a secure environment for code execution and is deployed at `http://localhost:8111` by default:
```bash
# Build and start the Docker sandbox (Docker must be running)
bash sandbox_build_and_run.sh
```

> **Note**: To change the sandbox port, modify the port configuration in `src/evaluation/worker.py`.

### 3.2 Run Evaluation
After the sandbox is successfully started, execute the evaluation script to filter correct results:
```bash
cd src
python filter_correct_trajectory.py \
 --input_path ../rollout_results/query_only.jsonl \  # Replace with your actual rollout result path
 --num_workers 64 \                                  # Number of parallel evaluation workers
 --output_path ../evaluation_results/correct_trajectories.jsonl  # Optional: Path to save correct trajectories
```

## 4. Notes
- Adjust `--num_workers` based on your hardware resources (avoid overloading the system)
- The sandbox must remain running during the entire evaluation process
- All output paths will be created automatically if they do not exist