AI Medical Consultant – LLM Fine-Tuning Project
Project Overview:

Built a domain-specific medical question-answering assistant by fine-tuning an open-source Large Language Model.
Applied parameter-efficient fine-tuning (LoRA) to adapt the base model for structured medical responses.
Developed an end-to-end training pipeline from dataset preprocessing to inference testing.
Executed training in Google Colab using GPU acceleration.

Objective

Create a medical AI assistant capable of answering health-related questions in a structured format.
Improve domain relevance using supervised fine-tuning on medical Q&A data.
Maintain computational efficiency using LoRA instead of full model fine-tuning.

Model Architecture

Base Model: (Replace with your model name – e.g., Mistral-7B / LLaMA / Phi-2)
Fine-Tuning Strategy: LoRA (Low-Rank Adaptation)
Training Framework: HuggingFace Transformers + TRL (SFTTrainer)
Optimization: Parameter-efficient fine-tuning to reduce memory footprint
Hardware: NVIDIA T4 GPU (Google Colab)

Dataset Preparation

Original dataset columns:

Question

Response

Complex_CoT (excluded from final training format)

Converted dataset into instruction-response format:

Question:
<Medical Question>

Answer:
<Structured Medical Response>

Removed null entries and ensured consistent formatting.

Structured data into a single text field for supervised fine-tuning.

Training Configuration:

Batch Size: 2
Epochs: 1
Learning Rate: 2e-4
Gradient Accumulation: Applied where required
Logging: Disabled external tracking (W&B disabled)
Trainer Used: SFTTrainer

Implementation Pipeline:

Installed and configured required libraries (Transformers, TRL, Unsloth).
Loaded base LLM and tokenizer.
Applied LoRA configuration for efficient fine-tuning.
Formatted dataset into structured prompt-response format.
Initialized TrainingArguments.
Trained using SFTTrainer.
Saved fine-tuned model weights.

Example Output:

Input:
What are the symptoms of diabetes?

Output:
Common symptoms include increased thirst, frequent urination, unexplained weight loss, fatigue, and blurred vision. Medical consultation is recommended for proper diagnosis.

Tech Stack:

Python
PyTorch
HuggingFace Transformers
TRL
Unsloth
Datasets
Google Colab 

Training Outcome:

1)Fine-tuning completed successfully without runtime or CUDA errors.
2)Model converged for 1 full epoch on domain-specific medical Q&A data.
3)Training executed on NVIDIA T4 GPU in Google Colab.
4)LoRA adapters successfully attached and trained.
5)Final fine-tuned model weights saved for downstream inference.

Key Learning Outcomes:

1)Understood supervised fine-tuning workflow for LLMs.
2)Implemented parameter-efficient training using LoRA.
3)Managed dependency conflicts and GPU environment setup.
4)Debugged training pipeline errors (W&B, dataset formatting, CUDA).
5)That shows engineering maturity.
