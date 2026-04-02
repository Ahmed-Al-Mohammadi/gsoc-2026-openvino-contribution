# 🚀 GSoC 2026 — OpenVINO Toolkit Contribution

[![GSoC 2026](https://img.shields.io/badge/GSoC-2026-red?logo=google)](https://summerofcode.withgoogle.com/)
[![OpenVINO](https://img.shields.io/badge/OpenVINO-Toolkit-blue?logo=intel)](https://github.com/openvinotoolkit/openvino)
[![PR Status](https://img.shields.io/badge/PR-%2335006-green?logo=github)](https://github.com/openvinotoolkit/openvino/pull/35006)

## 👤 About Me
- **Name:** Ahmed Yasser Sayed
- **University:** Modern Academy Maadi, Cairo, Egypt
- **Specialization:** AI, Deep Learning & Computer Vision
- **GitHub:** [Ahmed-Al-Mohammadi](https://github.com/Ahmed-Al-Mohammadi)
- **LinkedIn:** [ahmed-yasser-sayed-ai](https://linkedin.com/in/ahmed-yasser-sayed-ai)

---

## 📌 GSoC 2026 Proposal

**Organization:** OpenVINO Toolkit (Intel)

**Project:** Create Interactive Jupyter Notebook: YOLOv11 Object Detection with OpenVINO Optimization

**Description:**
A comprehensive, interactive Jupyter notebook demonstrating how to:
- Export YOLOv11 from Ultralytics to ONNX
- Convert to OpenVINO IR format
- Apply INT8 Post-Training Quantization using NNCF
- Benchmark inference across Intel CPU, GPU, and NPU
- Interactive real-time detection demo

---

## 🔧 Prerequisite Contribution

### PR #35006 — Improve logging for torch.compile OpenVINO backend

**Issue:** [#33116](https://github.com/openvinotoolkit/openvino/issues/33116)
**PR:** [openvinotoolkit/openvino#35006](https://github.com/openvinotoolkit/openvino/pull/35006)

**What was done:**
- Added debug log when OpenVINO backend starts subgraph compilation
- Added debug log when cached model is loaded from disk
- Added debug log when subgraph is successfully compiled
- Added debug log for fully/partially supported model status
- Changed fallback exception message from `debug` to `warning` to clearly notify users when model falls back to native PyTorch

**Code changed:**
```
src/bindings/python/src/openvino/frontend/pytorch/torchdynamo/backend.py
```

---

## 💻 Key Change
```python
# Before: users had no visibility into OpenVINO execution
logger.debug(f"Failed in OpenVINO execution: {e}")

# After: clear warning when falling back to PyTorch
logger.warning("OpenVINO backend: Failed to compile subgraph with OpenVINO. "
               "Falling back to native PyTorch. Reason: %s", e)

# New: users can now see when OpenVINO is active
logger.debug("OpenVINO backend: Starting compilation of subgraph.")
logger.debug("OpenVINO backend: Subgraph successfully compiled with OpenVINO.")
logger.debug("OpenVINO backend: Model is fully supported by OpenVINO.")
```

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-Advanced-blue?logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-orange?logo=pytorch)
![TensorFlow](https://img.shields.io/badge/TensorFlow-orange?logo=tensorflow)
![OpenVINO](https://img.shields.io/badge/OpenVINO-blue?logo=intel)
![YOLOv11](https://img.shields.io/badge/YOLOv11-Computer_Vision-green)

---

## 📅 Timeline

| Date | Milestone |
|------|-----------|
| March 28, 2026 | Submitted prerequisite PR #35006 |
| March 31, 2026 | Submitted GSoC 2026 Proposal |
| April 30, 2026 | GSoC Results Announcement |
| June 2026 | Coding Period Begins (if accepted) |

---

> *"Making AI inference faster and easier to deploy — one notebook at a time."*
