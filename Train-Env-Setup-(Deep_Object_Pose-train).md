# WSL2 (Ubuntu22.04)
## Step#0: Install training environment as the author recommended
refer to `Deep_Object_Pose/train/README.md`  
https://github.com/ph-chiu/Deep_Object_Pose/tree/master/train

## Step#1: Change packages version
### Install CUDA-supported torch
torch==2.1.2+cu121  
torchaudio==2.1.2+cu121  
torchvision==0.16.2+cu121  

https://pytorch.org/get-started/locally/ 
https://pytorch.org/get-started/previous-versions/

### Change numpy version from 2.X to 1.X
numpy==1.26.4
