# KungFuCap: Monocular Martial 3D Reconstruction via Gaussian Splatting and Diffusion-Guided View Synthesis

[Project Page](https://github.com/tigerya/KungFuCap); 

---
## Install

please run it on ubantu20.04 & cuda11.8

```shell
bash install.sh
```

## Prepare Data

### SMPL

Download SMPL v1.1 `SMPL_python_v.1.1.0.zip` from [SMPL official website](https://smpl.is.tue.mpg.de/download.php) and move and rename `SMPL_python_v.1.1.0/smpl/models/*.pkl` to `PROJECT_ROOT/data/smpl_model` So you can get:

```
PROJECT_ROOT/data/smpl_model
	├── SMPL_FEMALE.pkl
	├── SMPL_MALE.pkl
	├── SMPL_NEUTRAL.pkl

# to check the version of SMPL, here is the checksum of female pkl we are using
cksum SMPL_FEMALE.pkl
3668678829 247530000 SMPL_FEMALE.pkl
```

### dataname

Download [yongchun](link) move to ./data/insav_wild

```
PROJECT_ROOT/data/insav_wild
	├── 000_a_magicman_2view
	├── 000_b_magicman_2view
	├── 001_a_magicman_2view
```

## run

```shell
sh ./autorun.sh
```

### TODO

- todo