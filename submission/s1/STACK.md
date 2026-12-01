# S1 GPU stack

## Environment recorded for this run

Values below are from `results/env.json`:

- OS: Windows 10, Python 3.11.9
- GPU: NVIDIA GeForce GTX 1650, 4096 MiB, compute capability 7.5 (`sm_75`)
- NVIDIA driver: 621.47 (WDDM)
- PyTorch: 2.14.1+cu126; CUDA runtime reported by PyTorch: 12.6
- cuDNN: 9.10.2
- CUDA is visible to PyTorch: yes

## Layer sequence

GTX 1650 hardware (`sm_75`) → NVIDIA Windows display/compute driver 621.47 → CUDA 12.6 runtime used by the PyTorch build → cuDNN 9.10.2 for supported neural-network operations → PyTorch 2.14.1+cu126 → torchvision ResNet-18 pipeline.

The `torch_cuda` value identifies the CUDA runtime associated with this PyTorch build; it does not by itself report the separately installed CUDA Toolkit version.

## Compatibility questions

1. If a PyTorch build uses a CUDA runtime newer than the installed driver can support, CUDA initialization or the first CUDA operation can fail with an insufficient-driver error (for example, `CUDA driver version is insufficient for CUDA runtime version`). The incompatibility is at the CUDA runtime–driver boundary; it is not a Python syntax or model-code error.
2. This GPU is `sm_75`. A binary image compiled only for `sm_90` is not a compatible GPU machine-code image for it. If no compatible PTX is available for JIT compilation, kernel launch fails, commonly with a “no kernel image is available for execution on the device” error.
