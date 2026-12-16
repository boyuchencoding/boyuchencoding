# Hi, I'm Boyu Chen 👋

Data Science graduate student at **NYU Center for Data Science**. I work on **multilingual NLP, speech, and trustworthy ML evaluation**: building careful experiment pipelines, measuring things honestly, and explaining where models break.

- 🔬 Interests: LLM reasoning, multilingual speech/NLP, interpretability & visualization for ML
- 🛠️ Toolbox: Python · PyTorch · Hugging Face · vLLM · NVIDIA NeMo · pandas / scikit-learn · D3.js · FastAPI · MongoDB · Slurm/HPC
- 📫 Reach me: https://linkedin.com/in/boyu-chen-a90b5b2a6 · boyuchen2025@outlook.com

---

## 📌 Featured Projects

### 🧠 [Which Language Do LLMs Think In?](https://github.com/boyuchencoding/CoT-language-transition-analysis)
*DS-GA 1011 NLP with Representation Learning · final project · ACL-format paper*

When an LLM solves a math word problem posed in Chinese, does it reason in Chinese, switch to English, or mix the two? I studied the reasoning language of four open 7–8B models (Qwen2.5-7B, Llama-3.1-8B, Qwen3-8B, DeepSeek-R1-Distill-Qwen-7B) on MGSM.

- Built a step-level language labeler (validated by blind hand annotation) and a step-role tagger (restate / plan / compute / verify) to locate *where* switches happen
- Hazard model + question-feature prediction of language switches; Wilson CIs throughout
- Tested whether forcing the reasoning language (instructions, prefilling, instruction placement) changes accuracy
- **Stack:** vLLM, Hugging Face, Slurm, pytest

### 🎙️ [Multilingual Speaker Diarization with VibeVoice-ASR](https://github.com/boyuchencoding/vibevoice-babel-diarization)
*NYU DS-GA 1006 Capstone 2026 · team project · my part: VibeVoice-ASR*

How well does a speech LLM diarize languages it never saw in training? I adapted Microsoft VibeVoice-ASR into a diarization system and evaluated it on all 25 IARPA Babel languages with leave-one-language-group-out folds.

- LoRA fine-tuning of the Qwen2 backbone on ~980 h of Babel audio cut DER from **48.5% to 37.7–41.2%** across the 5 folds, below the pretrained NeMo Sortformer and pyannote baselines
- Designed the speech/silence rule for converting LLM transcript segments into RTTM (alone worth 2.8–3.7 DER points) and a recovery parser for truncated JSON output
- Loop-aware decoding: greedy first, resume with sampling when the model gets stuck repeating
- **Stack:** PyTorch, Hugging Face PEFT, Slurm on 2× L40S

### 🔍 [Projection Trust Lens](https://github.com/xiaodu37411/Projection_Trust_Lens)
*DS-GA 3001 Visualization for ML · team of 3 with Xiao Du, Yiyang Li*

When two images look close in a t-SNE/UMAP plot, are they close in the model's feature space too? A D3 dashboard that tracks a selected image across eight t-SNE/UMAP maps and shows its 10 nearest neighbors before and after projection (ResNet-18, ViT-B/16, CLIP features on CIFAR-10).

- **My part:** framed the problem, designed the per-point trust score (agreement across projections + fidelity to original neighbors + cluster coherence), ran the synthetic experiments and ROC AUC comparisons, led the live demo
- Score beat agreement alone on 13 of 18 synthetic data sets (mean AUC gain 0.002–0.187 per case); reported honestly that local continuity scored higher in 5 of 6 cases, and that HDBSCAN finds clusters even in pure noise
- **Stack:** Python, scikit-learn, UMAP, HDBSCAN, D3.js, FastAPI

---

## 📊 GitHub Stats

![Boyu's GitHub stats](https://github-readme-stats.vercel.app/api?username=boyuchencoding&show_icons=true&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=boyuchencoding&layout=compact&hide_border=true)
