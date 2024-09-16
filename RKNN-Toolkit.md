## Installing the Toolkit

```
# Create Projects folder
mkdir Projects
cd Projects

# Download RKNN-Toolkit2 repository
git clone https://github.com/airockchip/rknn-toolkit2.git

# Download RKNN Model Zoo repository
git clone https://github.com/airockchip/rknn_model_zoo.git

```

## Create a conda environment

$ conda --version
conda 23.10.0


Create a conda environment
```conda create -n rknn python=3.8```

Activate the conda environment
```conda activate rknn```

Deactivate the environment
```conda deactivate```

## Installing RKNN Toolkit

```
# Navigate to the rknn-toolkit2 directory
cd Projects/rknn-toolkit2/rknn-toolkit2
# Choose the appropriate requirements file according to your python version
pip install -r packages/requirements_cp38-1.6.0.txt -i https://mirror.baidu.com/pypi/simple
# Choose the appropriate wheel package file according to your python version and processor architecture:
pip install packages/rknn_toolkit2-1.6.0+81f21f4d-cp38-cp38-linux_x86_64.whl
```