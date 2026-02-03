## start
```sh
conda create -n se-bench python==3.12
conda activate se-bench
cd SE-Bench
pip install -r requirements.txt
```

## rollout

If you want to rollout without api document, please run ```src/query_only.py```.
You can modify the arguments on your needs.
You can deploy your model with vLLM or SGLang, and point the ```--host``` and ```--ports```.
You can also use openAI models, and point the ```--base_url``` and ```--api_key```.

```sh
cd src
python query_only.py \
 --num_workers 1\
 --input_path ../datasets/single_test.jsonl \
 --output_path ../rollout_results/query_only.jsonl \
 --model_name Qwen3-8B \
 --host localhost \
 --ports 8800  \
 --sample_count 1 \
 --temperature 0.6 \
 --max_length 8192
```

If you want to rollout without api document, please run ```src/query_doc.py```.
```sh
cd src
python query_doc.py \
 --num_workers 1\
 --input_path ../datasets/single_test.jsonl \
 --output_path ../rollout_results/query_only.jsonl \
 --doc_path ../random_numpy_package_bk/results/all.jsonl \
 --model_name Qwen3-8B \
 --host localhost \
 --ports 8800  \
 --sample_count 1 \
 --temperature 0.6 \
 --max_length 8192
```

## evaluation

First, you need to build a docker sandbox by running ```sandbox_build_and_run.sh```.
This sandbox will build a zwc environment to execute code.
By default, the sandbox will be built on ```http://localhost:8111```, you can change the port by modify ```src/evaluation/worker.py```

```sh
bash sandbox_build_and_run.sh
```

Wait until the sandbox is successfully built, and then you can run the evaluation by running ```src/filter_correct_trajectory.py```.
You can point the ```--output_path``` to write the correct trajectories.

```sh
cd src
python filter_correct_trajectory.py \
 --input_path ../rollout_results/query_only.jsonl \
 --num_workers 64
```