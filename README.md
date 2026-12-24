# SpaRTA: Spectral Disentanglement: Rank-Aware Task Adaptation for Rehearsal-free Continual Learning in LLMs

[arXiv](https://arxiv.org/abs/2502.11482) · [ACL Anthology](https://aclanthology.org/2026.acl-long.334/)

## 🛠 Requirements

Install LLaMA-Factory following [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory).

```bash
cd SpaRTA
pip install -e ".[torch,metrics]"
```

## 💡 Data

- `data` folder has 15 tasks of Long Sequence Benchmark.

- Download the datasets from official websites.

- We unified the formats of the above datasets; prepare them from the official sources.


## Run

```shell
bash config/run.sh ${num_gpus} ${gpus} ${model} ${tuning_method} ${bs} ${lr_type} ${lr} ${filter} ${mode} ${select} ${r} ${deepspeed} ${data_rank1} ${data_rank2} ${restore} ${scale} ${adaprompt} ${reinit} ${ortho_mu} ${gap_layers} ${bakebone} ${nomlp} ${project} ${replay}
```

### LLaMA2-7B

#### LoRA

```shell
bash config/run.sh 2 0,1 llama2-7b lora 16 constant 1e-4 0 all 0 8 -1 0 0 0 0 0 0 0 0 0 0 0 0
```

#### LoRAReplay

```shell
bash config/run.sh 2 0,1 llama2-7b lora 16 constant 1e-4 0 all 0 8 -1 0 0 0 0 0 0 0 0 0 0 0 1
```

#### DATA

```shell
bash config/run.sh 2 0,1 llama2-7b data 1 constant 1e-4 0 all 0 8 -1 2 8 0 0 8 1 1 4 0 0 0 0
```

### RoboBrain 2.0-3B

#### LoRA

```shell
# Alias in this repo: robobrain2-3b -> BAAI/RoboBrain2.0-3B
# (You can also pass the full HF id `BAAI/RoboBrain2.0-3B` as the 3rd arg.)
bash config/run.sh 2 0,1 robobrain2-3b lora 8 constant 1e-4 0 all 0 8 -1 0 0 0 0 0 0 0 0 0 0 0 0
```

### RoboBrain 2.5-4B

#### LoRA

```shell
# Alias in this repo: robobrain2.5-4b -> BAAI/RoboBrain2.5-4B
# (You can also pass the full HF id `BAAI/RoboBrain2.5-4B` as the 3rd arg.)
bash config/run.sh 2 0,1 robobrain2.5-4b lora 8 constant 1e-4 0 all 0 8 -1 0 0 0 0 0 0 0 0 0 0 0 0
```

### Details

Coming Soon!

## 🤝 Referencing and Citing 

If you find our work useful in your research and would like to cite our project, please use the following citation: found this work useful, please consider giving this repository a star and citing our paper as follows:
```bibtex
@inproceedings{liao-etal-2026-spectral,
    title = "Spectral Disentanglement: Rank-Aware Task Adaptation for Rehearsal-free Continual Learning in {LLM}s",
    author = "Liao, Huanxuan  and
      He, Shizhu  and
      Hao, Yupu  and
      Wang, Yequan  and
      Teng, Wenhao  and
      Liao, Xiangwen  and
      Zhao, Jun  and
      Liu, Kang",
    booktitle = "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.acl-long.334/",
    doi = "10.18653/v1/2026.acl-long.334",
    pages = "7360--7376",
    ISBN = "979-8-89176-390-6"
}
```
