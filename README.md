# CareDrive-V2: Single-Trajectory Refinement Across Driving Planners

**Xiao Ma<sup>†</sup>, Yijun Chen<sup>†</sup>, Zhiquan Hu, Jicheng Zhao, Lin Zhang, Ran Ji, Jie Huang, Changwang Zhang, Chuang Dai**

<sup>†</sup> Xiao Ma and Yijun Chen contributed equally and share first authorship.

## Abstract

Building on CARE-Drive v1, we introduce **CareDrive-V2**, a new refinement strategy that lets a single set of experts improve trajectories from different driving planners. The experts start from the planner's chosen trajectory and iteratively refine its waypoints and headings. In each round, they compare candidate corrections with the original plan and select an update based on predicted progress and risk. With the same weights and decision rule, CareDrive-V2 improves all nine planners on both evaluation splits, including one planner held out throughout development. Gains average **+2.35 PDMS points** on NAVTEST and **+1.21 points** on the confirmation split. CareDrive-V2 achieved **97.278 PDMS** on NAVSIM v1, ranking **third** on the public leaderboard in December 2026.

## NAVSIM v1 Public Leaderboard · Top 15 · December 2026

![NAVSIM v1 top 15 in December 2026. CareDrive-V2 ranks third with 97.278 PDMS.](navsim-v1-top15.png)
