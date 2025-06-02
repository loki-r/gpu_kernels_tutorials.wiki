Welcome to the gpu_kernels_tutorials wiki!

Gemini deep research report on LLM SDK for different hardwares : 

| Hardware Vendor/Platform | Specific Hardware | Primary SDK/Toolkit | PyTorch Conversion Method | Key PyTorch Conversion Tools/APIs | Transformer-Specific Support/Notes | Target Use Cases |
|---|---|---|---|---|---|---|
| Intel | Xeon CPU, Iris Xe/Arc GPU, VPU | OpenVINO™ Toolkit | Both | openvino.convert_model, torch.compile(backend="openvino"), torch.onnx.export + OpenVINO Model Converter | Optimized kernels, Llama/Stable Diffusion examples for torch.compile, dynamic shapes | Cloud, Edge, PC |
| NVIDIA | Data Center GPUs (A100, H100), RTX GPUs, Jetson | CUDA, TensorRT, Torch-TensorRT | Both | torch_tensorrt.dynamo.compile, torch.onnx.export + TensorRT parser/ORT TRT EP | Highly optimized kernels, attention plugins, large tensor support. Some known issues with specific models/configurations | Cloud, Edge, PC |
| ARM | Cortex-A CPUs, Ethos-U NPUs, Mali GPUs | ExecuTorch, Arm NN SDK, Direct PyTorch | Both | torch.export.export + to_edge_transform_and_lower (ExecuTorch), torch.onnx.export + armnnOnnxParser, torch.jit.script | XNNPACK (CPU), Ethos-U NPU delegate (ExecuTorch). Arm NN ONNX parser op support needs checking for transformers | Edge, Mobile, Embedded |
| AMD | Instinct™ GPUs, Radeon™ GPUs | ROCm™, MIGraphX, Torch-MIGraphX | Both | Direct PyTorch on ROCm, torch.compile(backend="migraphx"), torch.onnx.export + ORT MIGraphX EP | Transformer Engine on ROCm, LLM serving frameworks (vLLM, TGI), FP8 support on MI300X | Cloud, HPC, PC |
| Qualcomm | Snapdragon® SoCs (Kryo CPU, Adreno GPU, Hexagon NPU), Cloud AI 100 | QNN SDK, ExecuTorch, SNPE, Efficient-Transformers | Both | qnn-pytorch-converter, torch.export.export + QNN delegate (ExecuTorch), snpe-pytorch-to-dlc, qualcomm_efficient_converter | QNN for on-device, Efficient-Transformers lib for Cloud AI 100 (LLMs) | Mobile, Edge, Cloud AI |
| Apple | Apple Silicon (M-series, A-series) with ANE | Core ML Tools | Direct | torch.jit.trace or torch.export.export + coremltools.convert() | Direct conversion recommended. MobileBERT, OpenELM examples. Optimizations for ANE | Mobile, PC (Apple Eco) |
| Google Cloud | Cloud TPUs | PyTorch/XLA | Integrated Execution | xm.xla_device(), xm.mark_step() | TPUs optimized for large matrix ops. JetStream for PyTorch LLM inference | Cloud (GCP) |
| AWS | Inferentia, Trainium | AWS Neuron SDK | Direct | torch_neuronx.trace() | Requires return_dict=False for many Hugging Face transformers. Successful porting of diverse transformer models shown | Cloud (AWS) |
| Multiple (via ONNX) | Various CPUs, GPUs, NPUs | ONNX Runtime | ONNX | torch.onnx.export (via PyTorch native or Hugging Face Optimum) + ORT EPs | ORT Transformers Optimization Tool for advanced tuning. Broad hardware access via EPs | Cross-Platform |
