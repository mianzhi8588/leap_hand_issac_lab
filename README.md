# LEAP Hand Isaac Lab Trained Policy

This repository stores trained policy checkpoints for the LEAP Hand cube reorientation task in Isaac Lab.

## Task

- Task: Isaac-Reorient-Cube-Leap
- Framework: Isaac Sim 4.5 + Isaac Lab 2.1.0
- RL backend: rl_games PPO
- GPU used for local training: NVIDIA GTX 1660 Ti Mobile
- Final reward: approximately 100926.6
- Final checkpoint: `checkpoints/leap_hand_reorient_ep_913_rew_100926.6.pth`
- Best checkpoint: `checkpoints/leap_hand_reorient.pth`

## Local modifications

The original LEAP Hand task configuration was adjusted for a 6GB GPU:

1. Reduced PhysX GPU contact buffers in `configs/leap_hand_env_cfg.py`
2. Adjusted PPO minibatch size in `configs/rl_games_ppo_cfg.yaml`

## Play command

```bash
cd ~/LEAP_Hand_Isaac_Lab

~/IsaacLab/isaaclab.sh -p scripts/rl_games/play.py \
  --task Isaac-Reorient-Cube-Leap \
  --num_envs 1 \
  --checkpoint /path/to/leap_hand_reorient.pth
