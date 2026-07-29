# Run Ollama on Your Own Machine

Deploy and run a local Large Language Model (LLM) using Ollama on Windows, explore offline AI capabilities, and create a custom AI assistant using a Modelfile.

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![AI](https://img.shields.io/badge/AI-Ollama-green)

---

## 📖 Project Overview

This project demonstrates how to install and configure **Ollama** on a Windows machine to run open-source Large Language Models (LLMs) locally without requiring internet access or API keys.

During the project, I downloaded the **Qwen2.5:0.5B** model, interacted with it through the command line, explored the limitations of local AI models, and created a custom AI persona using a **Modelfile**.

This project provided hands-on experience with local AI deployment, prompt engineering, and AI model customisation while strengthening my understanding of privacy-focused AI solutions.

---

##  Objectives

- Install Ollama on Windows
- Download and run a local LLM
- Interact with the model using the terminal
- Understand the capabilities and limitations of local AI
- Create a custom AI assistant using a Modelfile

---

##  Architecture

```text
        User
          │
          ▼
      Ollama CLI
          │
          ▼
   Qwen2.5:0.5B Model
          │
          ▼
     AI Generated Response
```



## Features

- Install and configure Ollama
- Run AI models locally
- No API keys required
- Offline AI interaction
- Create custom AI personas
- Learn prompt engineering fundamentals

---

##  Prerequisites

Before starting this project, ensure you have:

- Windows PowerShell
- Administrator privileges
- Internet connection (for downloading Ollama and the model)

---

#  Project Steps

## 1. Install Ollama

Download and install Ollama from the official website.

Verify the installation:

```powershell
ollama --version
```

**Screenshot**

> *(Insert installation screenshot here)*

---

## 2. Download a Local AI Model

Pull the lightweight Qwen model.

```powershell
ollama pull qwen2.5:0.5b
```

This downloads the model locally so it can run without cloud services.

**Screenshot**

> *(Insert model download screenshot here)*

---

## 3. Run the Model

Start an interactive chat session.

```powershell
ollama run qwen2.5:0.5b
```

Ask questions such as:

```
What is the capital of France?
```

The model generates responses directly from your computer.

**Screenshot**

> *(Insert chat screenshot here)*

---

## 4. Explore Local AI Limitations

I tested whether the model could access my personal files or information.

I discovered that local models only know what they were trained on and cannot access personal documents without additional tools such as **Retrieval-Augmented Generation (RAG)**.

**Screenshot**

> *(Insert limitation test screenshot here)*

---

## 5. Create a Custom AI Persona

Create a Modelfile.

Example:

```Dockerfile
FROM qwen2.5:0.5b

SYSTEM """
You are a friendly coding tutor.

Always explain concepts clearly.

Use beginner-friendly examples.
"""
```

Build the new model.

```powershell
ollama create coding-tutor -f Modelfile
```

Run it.

```powershell
ollama run coding-tutor
```

**Screenshot**

> *(Insert custom persona screenshot here)*

---


---

