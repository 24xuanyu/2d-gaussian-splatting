# 2DGS Improvement Branch

This branch implements two local method-level changes for the SLAM final project:

1. Edge-aware normal consistency loss.
2. Visibility-aware low-contribution surfel pruning.

The default behavior is unchanged. Both improvements are disabled unless their command-line flags are provided.

## Environment

This Windows reproduction uses:

- Python 3.10.20
- PyTorch 2.5.1 with CUDA 12.4
- CUDA Toolkit 12.4
- Visual Studio 2022 BuildTools
- NVIDIA GeForce RTX 4060 Laptop GPU, 8GB VRAM

The local environment path is:

```powershell
D:\slam\envs\2dgs
```

## Baseline Commands

Synthetic scene:

```powershell
D:\slam\envs\2dgs\python.exe train.py -s D:\slam\data\rendering\nerf_synthetic\lego -m D:\slam\experiments\2dgs_baseline\lego --white_background --eval --iterations 30000 --test_iterations 7000 30000 --save_iterations 7000 30000
```

Real COLMAP scene:

```powershell
D:\slam\envs\2dgs\python.exe train.py -s D:\slam\data\rendering\360_v2\counter -m D:\slam\experiments\2dgs_baseline\counter -r 4 --eval --depth_ratio 0 --iterations 30000 --test_iterations 7000 30000 --save_iterations 7000 30000
```

## Improvement Commands

Synthetic scene:

```powershell
D:\slam\envs\2dgs\python.exe train.py -s D:\slam\data\rendering\nerf_synthetic\lego -m D:\slam\experiments\2dgs_improvement\lego --white_background --eval --iterations 30000 --test_iterations 7000 30000 --save_iterations 7000 30000 --edge_aware_normal --normal_edge_weight_min 0.25 --normal_edge_sensitivity 2.5 --visibility_prune --visibility_prune_start_iter 16000 --visibility_prune_interval 1000 --visibility_prune_min_views 2 --visibility_prune_min_contribution 0.01 --visibility_prune_max_fraction 0.03
```

Real COLMAP scene:

```powershell
D:\slam\envs\2dgs\python.exe train.py -s D:\slam\data\rendering\360_v2\counter -m D:\slam\experiments\2dgs_improvement\counter -r 4 --eval --depth_ratio 0 --iterations 30000 --test_iterations 7000 30000 --save_iterations 7000 30000 --edge_aware_normal --normal_edge_weight_min 0.25 --normal_edge_sensitivity 2.5 --visibility_prune --visibility_prune_start_iter 16000 --visibility_prune_interval 1000 --visibility_prune_min_views 2 --visibility_prune_min_contribution 0.01 --visibility_prune_max_fraction 0.03
```

## Evaluation

Render and evaluate after training:

```powershell
D:\slam\repro_2dgs\render_eval_improvement.ps1
```

For logged training, rendering, metric evaluation, and GPU memory sampling:

```powershell
D:\slam\repro_2dgs\run_full_improvement_with_logs.ps1
```

## Method Details

Edge-aware normal consistency replaces the uniform normal consistency average with an image-gradient-weighted average. Strong RGB edges receive lower normal-loss weights, reducing over-smoothing across object boundaries and high-frequency texture discontinuities.

Visibility-aware pruning keeps a moving window of per-Gaussian visibility and a simple contribution proxy based on opacity and projected radius. After densification, Gaussians with both low visibility and low average contribution are pruned with a capped fraction per pruning step.

## Logs

Baseline logs:

```text
D:\slam\experiments\2dgs_baseline\logs
```

Improvement logs:

```text
D:\slam\experiments\2dgs_improvement\logs
```
