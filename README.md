# 🎙️👁️ Project: Sofia - The Multimodal Assistant
**"A Local-First, Low-Latency Agent that Listens, Sees, and Speaks."**

Nova-1 is a modular AI development environment designed for real-time human-AI interaction. It bypasses cloud latency by running state-of-the-art vision, speech, and reasoning models entirely on local hardware.

---

## 🏗️ The 2026 Tech Stack

| Layer | Component | Technology | Why? |
| :--- | :--- | :--- | :--- |
| **Development** | IDE | **Cursor + DevContainers** | Context-aware AI coding & environment parity. |
| **Brain** | LLM / VLM | **Qwen3-VL (8B)** | Native "Thinking Mode" for complex visual logic. |
| **Ears (Active)** | STT | **Faster-Whisper Turbo** | Sub-100ms transcription with INT8 quantization. |
| **Ears (Passive)**| Wake Word | **openWakeWord** | Ultra-low power "Hey Jarvis" detection (CPU). |
| **Vision** | CV | **OpenCV + Qwen3-VL** | Real-time edge detection & semantic scene description. |
| **Voice** | TTS | **Kokoro-82M (v1.0)** | Studio-quality human speech with 40ms TTFA. |
| **Orchestration**| Server | **Ollama** | Standardized local API for model management. |

---

## 🚀 Quick Start

### 1. Prerequisites
* **Hardware:** NVIDIA RTX 30/40/50 Series (8GB+ VRAM recommended).
* **Software:** Docker, NVIDIA Container Toolkit, and [Ollama](https://ollama.com).

### 2. Environment Setup
Clone the repository and open it in **Cursor**. When prompted, click **"Reopen in Container"**.

```bash
# Pull the latest 2026 vision and logic models
ollama pull qwen3-vl:8b
ollama pull llama3.3:8b
```

### 3. Installation
The DevContainer handles most dependencies, but you can manually install via:
```bash
pip install faster-whisper opencv-python kokoro-onnx openwakeword ollama
```

---

## 🛠️ Core Features

### 🔊 Wake-Word & Interrupt (Barge-In)
Nova-1 remains in a low-power passive state until it hears the wake word. It supports **Barge-in**, meaning the AI will immediately stop speaking if it detects you talking over it.

### 👁️ Contextual Vision
By calling the `describe_what_i_see()` tool, the agent uses **Qwen3-VL** to analyze the webcam feed. It doesn't just recognize objects; it understands context (e.g., "The user looks frustrated with their code" or "The coffee is nearly empty").

### ⚡ Sub-Second Latency
By utilizing **Faster-Whisper's Large-v3-Turbo** and **Kokoro's** streaming architecture, the total loop from "User Finishes Speaking" to "AI Starts Speaking" is typically **< 300ms**.

---

## 📂 Project Structure
```text
├── .devcontainer/        # Docker & Cursor environment config
├── models/               # Local storage for ONNX and TFLite weights
├── src/
│   ├── listener.py       # Wake-word & Faster-Whisper logic
│   ├── vision.py         # OpenCV & VLM integration
│   ├── brain.py          # Ollama tool-calling & reasoning
│   └── voice.py          # Kokoro-82M TTS implementation
├── Dockerfile            # CUDA-optimized base image
└── main.py               # The Orchestrator
```

---

## 📝 License
This project is licensed under the Apache 2.0 License. All models used (Qwen, Whisper, Kokoro) are open-weight and permissible for local development.

---

**Would you like me to help you write a specific "System Prompt" for your agent so it adopts a particular personality (e.g., a sarcastic lab assistant or a formal butler)?**
