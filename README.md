# GAM-BRN

Official repository for **GAM-BRN: Geometry-Aware Multi-Task Learning for 3D Building Reconstruction from Off-Nadir Monocular Remote Sensing Images**.

## Status

Our manuscript is currently **under review**.  
The code, pretrained models, and related resources are being organized and will be released after the review process is completed.

## Overview

GAM-BRN is a geometry-aware multi-task reconstruction framework for 3D building reconstruction from off-nadir monocular remote sensing images.

It explicitly models the geometric coupling among:

- roof masks,
- footprint masks,
- roof-to-footprint offsets,
- building heights,
- off-nadir viewing geometry.

The framework introduces three levels of geometry-aware modeling:

- feature-level geometry awareness through GAConv and AOR,
- inference-level geometry reasoning through SOR and EST-Head,
- training-level geometric consistency through GCL.

It is designed to improve footprint extraction, offset estimation, and 3D building reconstruction under off-nadir imaging conditions, where roofs and ground footprints are displaced on the image plane.

## Repository Plan

This repository will include:

- training and inference code
- data preparation scripts
- model configuration files
- pretrained models
- evaluation scripts
- visualization tools
- usage instructions

## Citation

If you find this work relevant, please consider citing our paper after publication.  
The citation information will be updated here once the manuscript is accepted.
