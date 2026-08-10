# Spatial-node ablation-depth dataset

This repository contains the 45-node dataset underlying the spatial comparison between simulated and experimentally measured ablation depths reported in:

> Wan Li, Hui Xiang, Jiaxia Li, Xingzu Ming, Jun Wang, and Rong Wang, "Modeling and Experimental Validation of Dynamic Defocusing Effects in Femtosecond Laser Ablation of Complex Gear Surfaces."

## Data file

- `data/spatial_node_ablation_depth.csv`: measurements on a 5 × 9 spatial grid (five profile-direction rows and nine longitudinal-direction columns).

The CSV contains the node identifier, location description, local incidence angle, simulated ablation depth, experimental ablation depth, absolute error, and signed error. Depth and error values are expressed in micrometres (μm). The signed error is defined as:

`experimental depth - simulated depth`

Positive values therefore indicate that the experimental depth is greater than the simulated depth.

## Summary

- Number of nodes: 45
- Mean absolute error (MAE): 0.1307 μm
- Root-mean-square error (RMSE): 0.1367 μm
- Mean signed error: +0.0658 μm
- Maximum absolute error: 0.255 μm at node (3,5)

Summary values were calculated directly from the values stored in the CSV file.

## License

The dataset is available under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). Please cite the associated article and acknowledge this repository when reusing the data.

## Contact

Corresponding author: Rong Wang (`wangrong2301165@163.com`)
