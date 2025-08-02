# ChatGPT-In-Rust

An open-source chatbot web app built entirely in **Rust**, styled with **TailwindCSS**, and powered by local **GGML-format LLMs** like LLaMA and Vicuna. Built on the **Leptos** full-stack framework, this project runs completely offline — no OpenAI key or Python backend needed.

<p align="center">
  <img src="./demo.gif" alt="Demo" width="600" />
</p>


---

## ⚙️ Features

* 🦀 **Rust-only full-stack app** using Leptos (no Node.js, no Python)
* 🧠 Supports **local large language models (LLMs)** via the [`llm`](https://github.com/rustformers/llm) Rust crate
* 🎨 **TailwindCSS** frontend styling
* 🖥️ **Metal (macOS)** and **CUDA (NVIDIA GPU)** acceleration support
* 🔒 100% private and offline — no cloud APIs
* 💬 Basic chat interface built with performance and simplicity in mind

---

## 🚀 Setup & Installation

### 1. Install Prerequisites

You'll need:

* Rust nightly toolchain
* WASM target
* Trunk + cargo-leptos
* TailwindCSS

Run:

```bash
rustup toolchain install nightly
rustup target add wasm32-unknown-unknown
cargo install trunk cargo-leptos
npm install -D tailwindcss
```

---

### 2. Download a Supported Model

Download a **GGML-format** model from [Hugging Face](https://huggingface.co/models?search=ggml). Examples:

* [`Wizard-Vicuna-7B-Uncensored.ggmlv3.q4_K_S.bin`](https://huggingface.co/TheBloke/Wizard-Vicuna-7B-Uncensored-GGML)
* [`Wizard-Vicuna-30B-Uncensored.ggmlv3.q2_K.bin`](https://huggingface.co/TheBloke/Wizard-Vicuna-30B-Uncensored-GGML)

Update your `.env` file to include the absolute path to the model:

```env
MODEL_PATH=/absolute/path/to/model/Wizard-Vicuna-7B-Uncensored.ggmlv3.q4_K_S.bin
```

---

### 3. Run the Project Locally

1. In one terminal, build the Tailwind CSS output:

   ```bash
   npx tailwindcss -i ./input.css -o ./style/output.css --watch
   ```

2. In another terminal, start the Leptos server:

   ```bash
   cargo leptos watch
   ```

3. Open your browser and go to: [http://localhost:3000](http://localhost:3000)

---

## ✅ Verified Models

This app works well with:

* [`Wizard-Vicuna-7B-Uncensored.ggmlv3.q8_0.bin`](https://huggingface.co/TheBloke/Wizard-Vicuna-7B-Uncensored-GGML)
* [`Wizard-Vicuna-7B-Uncensored.ggmlv3.q4_K_S.bin`](https://huggingface.co/TheBloke/Wizard-Vicuna-7B-Uncensored-GGML)
* [`Wizard-Vicuna-30B-Uncensored.ggmlv3.q2_K.bin`](https://huggingface.co/TheBloke/Wizard-Vicuna-30B-Uncensored-GGML)

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Developed by Amay Tripathi**
GitHub: [@AmayTrip29](https://github.com/AmayTrip29)

---
