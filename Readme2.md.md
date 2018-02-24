## Waiting for you Generator (Style Transfer with Mask-CycleGAN)
[![Packagist](https://img.shields.io/badge/Pytorch-0.3.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Torchvision-0.2.0-red.svg)]()
[![Packagist](https://img.shields.io/badge/Python-3.5.2-blue.svg)]()

Abstract
---
This is the another version of waiting for you generator. The branch use original structure to enhance the render performance. The structure of generator is ResNet-6, and the normalization technique is instance normalization. Most of the important, this branch adopt original GAN loss as the cost function.     

Dataset
---
There are two modalities in the dataset:
* Real world modality: We capture the scan from two real-cover video. Additionally, the screen with much low brightness would be ignored in this image domain. [[link1](https://www.youtube.com/watch?v=HS-giu1EvWc)][[link2](https://www.youtube.com/watch?v=5aGRw0_gSxY)]    