# CryptPEFT Evaluation

This repository provides scripts for evaluating <a href="https://www.ndss-symposium.org/wp-content/uploads/2026-s1102-paper.pdf">CryptPEFT</a>, including utility assessment and privacy inference efficiency.

## Environment Setup

**Create Conda Virtual Environment:**

To set up the required environment, you can use the provided `environment.yml` file. Run the following command to create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate adapter310

#install SHAFT
git clone https://github.com/andeskyl/SHAFT
cd SHAFT
pip install .
```

## Evaluating CryptPEFT Utility

To evaluate the utility of CryptPEFT, run the following command:

```
bash /eval/eval_CryptPEFT.sh
```

Configuration:

You may need to modify the configuration in eval_CryptPEFT.sh as needed. For detailed parameter explanations, refer to the get_args_parser() function inside eval_CryptPEFT.py.

The eval_CryptPEFT.sh script takes several configuration options that control the evaluation process. These can be adjusted to suit your experimental setup. For a complete list of parameters and their descriptions, check out the get_args_parser() function in eval_CryptPEFT.py.
## Evaluating CryptPEFT Privacy-preserving Inference Efficiency

We used SHAFT in our evaluation, ensuring the use of the CrypTen library provided by [SHAFT](https://github.com/andeskyl/SHAFT).
Requirements:

    For CPU Evaluation: Ensure sufficient memory is available.
    For GPU Evaluation: Ensure at least two GPUs are available for evaluation.
    Ensure that the LAN or WAN network environment simulation is completed before the evaluation.


## Experiment Evaluation
E1: CRYPTPEFT Model Utility

Goal: Evaluate classification accuracy across datasets (CIFAR-10, CIFAR-100, etc.) using Utility-first and Efficiency-first strategies.

Execution:

```bash
bash AE/eval_model_utility.sh
Expected Output: Results are saved in AE/eval_result/. A typical result for CIFAR-100 (Efficiency-first) should show an accuracy of approximately 85.47%.
```

E2: Private Inference Latency (LAN & WAN)

Goal: Measure the end-to-end latency of private inference in simulated network environments using the tc (Traffic Control) tool.

Step 1: LAN Environment (1Gbps, 0.5ms delay)
Set network: sudo tc qdisc add dev lo root netem rate 1gbit delay 0.5ms

Run Inference (Open two terminals):

T1: ```bash AE/eval_CRYPTPEFT_PI.sh 0 LAN```

T2: ```bash AE/eval_CRYPTPEFT_PI.sh 1 LAN```

Step 2: WAN Environment (400Mbps, 4ms delay)
Reset & Set network: 

```bash
sudo tc qdisc del dev lo root
sudo tc qdisc add dev lo root netem rate 400mbit delay 4ms
```

Run Inference (Open two terminals):

T1: ```bash AE/eval_CRYPTPEFT_PI.sh 0 WAN```

T2: ```bash AE/eval_CRYPTPEFT_PI.sh 1 WAN```

Expected Results: CRYPTPEFT should achieve a significant speedup (approx. 20x) over the SFT baseline. Final logs are in AE/eval_private_inference_result/.

E3: Comparison with MPCViT
Goal: Compare CRYPTPEFT against the state-of-the-art MPCViT framework.

Execution: Follow the network simulation steps in E2, but run the following scripts:

LAN: ```bash AE/eval_MPCViT_PI.sh [0/1] LAN```

WAN: ```bash AE/eval_MPCViT_PI.sh [0/1] WAN```

Key Finding: CRYPTPEFT typically delivers higher utility and a speedup ranging from 9.19x to 13.14x.

E4: Efficiency of LinAtten
Goal: Compare the proposed LinAtten (Learnable Linear Attention) against other MPC-friendly attention mechanisms (e.g., MPCFormer, SHAFT).

Execution (Example for 1Gbps, 4ms latency):

T1: ```bash AE/ablation_LinAtten_PI.sh 0 1G```

T2: ```bash AE/ablation_LinAtten_PI.sh 1 1G```

Expected Output: View ablation_LinAtten_1G_CryptPEFT_cifar100. LinAtten should demonstrate significantly fewer communication rounds and lower communication costs.

🛠 Troubleshooting
Network Simulation: Ensure you run sudo tc qdisc del dev lo root to reset network conditions between experiments. Avoid using VSCode terminals for tc commands if they lack permissions.

Multi-Party Setup: Experiments E2-E4 require running two instances (Party 0 and Party 1) simultaneously in separate terminal windows to simulate secure multi-party computation.


Note: More Implementations details are provided in the appendix part of the paper.

# License
This project is under the MIT license.