# AI-Powered Image Generation Using Stable Diffusion, LLM Agents & LangGraph 🚀

An end-to-end Generative AI project that combines **Large Language Models (LLMs), AI Agents, LangGraph, and Stable Diffusion** to transform natural-language descriptions into AI-generated images.

The system takes a user's prompt, enhances it using an LLM-powered agent, validates the enhanced prompt, and generates an image using Stable Diffusion.

## 📌 Project Overview

Writing an effective prompt is an important part of text-to-image generation. A simple description may not provide enough visual details to achieve the desired result.

This project addresses that challenge by introducing an intelligent prompt enhancement agent into the image generation pipeline.

The user provides a description in natural language, and the system:

1. Receives the user's original prompt.
2. Uses an LLM agent to understand and enhance the description.
3. Generates a positive prompt and a negative prompt.
4. Validates the enhanced prompt.
5. Uses LangGraph to orchestrate the workflow and manage validation and retries.
6. Passes the final prompts to Stable Diffusion.
7. Generates and displays the final image.

## 🏗️ System Architecture

The project follows a multi-stage workflow:

```mermaid
flowchart TD
    A([User Input]) --> B[LLM Prompt Enhancement Agent]
    B --> C[Prompt Validation]
    C -->|Valid| D[Stable Diffusion]
    C -->|Invalid| E{Retry Limit}
    E -->|Retry| B
    E -->|Exceeded| F([End])
    D --> G[Generated Image]
    G --> H([Display and Save])
```

### Main Components

#### 1. Stable Diffusion

Explored the Stable Diffusion architecture, training concepts, and inference process.

The project uses the Stable Diffusion pipeline for text-to-image generation.

Key concepts explored:

- Text encoders.
- Latent space representation.
- Forward and reverse diffusion processes.
- U-Net denoising architecture.
- Cross-attention mechanisms.
- Variational Autoencoder (VAE).
- Inference and image decoding.

#### 2. LLM-Powered Prompt Enhancement Agent

An LLM agent improves the user's original description to make it more suitable for text-to-image generation.

The agent produces:

- **Enhanced Prompt:** A detailed description of the desired image, including visual elements, lighting, composition, colors, and artistic style.
- **Negative Prompt:** A description of unwanted visual characteristics to help guide image generation.

#### 3. LangGraph Workflow Orchestration

LangGraph manages the overall workflow by connecting the different components through nodes and conditional edges.

The workflow includes:

| Node | Responsibility |
|---|---|
| Enhance Prompt | Improves the original user description using the LLM agent. |
| Validate Prompt | Checks whether the enhanced prompt is valid. |
| Generate Image | Sends the enhanced and negative prompts to Stable Diffusion. |

The workflow also supports conditional routing and retry handling when prompt validation fails.

#### 4. Image Generation

After validation, the enhanced prompt is passed to the Stable Diffusion pipeline.

The model performs inference and generates the final image, which is then displayed and saved.

## 🛠️ Technologies & Tools

- **Python** – Main programming language.
- **PyTorch** – Deep learning framework.
- **Stable Diffusion** – Text-to-image generation model.
- **Hugging Face Diffusers** – Stable Diffusion pipeline.
- **Google Gemini API** – LLM used for prompt enhancement.
- **LangChain** – LLM integration and structured output.
- **LangGraph** – Agent workflow orchestration.
- **Pydantic** – Structured output validation.
- **Google Colab** – Development and execution environment.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
```

### 2. Install Dependencies

```bash
pip install -U diffusers transformers accelerate safetensors
pip install -U langgraph langchain langchain-google-genai pydantic
```

### 3. Configure the Gemini API Key

Get your API key from [Google AI Studio](https://aistudio.google.com/).

In Google Colab:

```python
from getpass import getpass
import os

os.environ["GOOGLE_API_KEY"] = getpass("Enter your Gemini API Key: ")
```


### 4. Load the Stable Diffusion Model

The project uses Stable Diffusion 1.5 through Hugging Face Diffusers.

```python
from diffusers import StableDiffusionPipeline
import torch

model_id = "stable-diffusion-v1-5/stable-diffusion-v1-5"

pipe = StableDiffusionPipeline.from_pretrained(
    model_id,
    torch_dtype=torch.float16
)

pipe = pipe.to("cuda")
pipe.enable_attention_slicing()
```

### 5. Run the Notebook

Open the notebook in Google Colab, configure your API key, execute the cells, and enter your desired image description.

## 💻 Example

**Original User Prompt:**

"A cat flying in space between stars and planets."

**Enhanced Prompt:**

A highly detailed, photorealistic cat floating gracefully in outer space, surrounded by glowing stars and colorful planets, cinematic lighting, realistic fur texture, deep space background, vibrant colors, professional digital photography, highly detailed composition.

**Negative Prompt:**

Blurry, low quality, distorted anatomy, extra limbs, deformed face, bad proportions, watermark, text, noise.

**Output:**

The enhanced prompt is passed to Stable Diffusion to generate the final image.

## 📚 Key Learning Outcomes

Through this project, I explored and practiced:

- Understanding Stable Diffusion architecture and its training and inference concepts.
- Working with text-to-image generative models.
- Understanding the role of prompt engineering in image generation.
- Building an LLM-powered prompt enhancement agent.
- Integrating LLMs using APIs.
- Using structured outputs with Pydantic.
- Designing agent workflows using LangGraph.
- Implementing conditional routing and retry mechanisms.
- Combining multiple AI components into an end-to-end application.

## 🙏 Acknowledgment

Special thanks to **Eng. Ahmed Essam** for providing this practical task and the opportunity to explore and apply Generative AI concepts.

---

**Built with curiosity and a passion for Generative AI.** 🚀
