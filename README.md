# Vertex AI Gemini Samples: Content Moderation & Asset Tagging

This repository contains a collection of Jupyter Notebooks demonstrating how to use the **Google Cloud Vertex AI SDK** and **Gemini Multimodal Models** to solve real-world content management challenges. 

The samples focus on automating content moderation (text and image) and intelligent asset tagging using complex, multimodal inputs.

## 📂 Repository Structure

```text
├── 1_text_content_moderation.ipynb      # Text analysis notebook (Markdown & Chat)
├── 2_image_content_moderation.ipynb     # Image analysis notebook (Visual compliance)
├── 3_multimodal_asset_tagging.ipynb     # Multimodal analysis notebook (Text + Image + Video)
├── sample_data/                         # Root directory for all sample datasets (sample files not included in this repo)
│   ├── 1_text_content_moderation/       # Input data for text moderation policies
│   │   ├── mod_descriptions/            # Folder containing Markdown (.md) files for long-form analysis
│   │   └── post_replies/                # Folder containing text files (e.g. replies.txt) for line-by-line analysis
│   ├── 2_image_content_moderation/      # Folder containing user screenshots for image moderation
│   └── 3_multimodal_asset_tagging/      # Root folder for complex assets (each mod has its own subfolder)
└── sample.env                           # Template for environment variables (rename to .env)
```

## 🚀 The Samples

### 1. Text Content Moderation
**Notebook:** `1_text_content_moderation.ipynb`

This sample builds a pipeline to moderate user-generated text against a set of safety policies defined in **System Instructions**.
*   **Features:**
    *   **Long-form analysis:** Iterates through a directory of Markdown (`.md`) files (e.g., Mod Descriptions) to check for prohibited content.
    *   **Short-form analysis:** Processes individual lines from a text file (e.g., `replies.txt`) to moderate chat messages or comments.
    *   **Structured Output:** Returns specific violation tags in JSON format.

### 2. Image Content Moderation
**Notebook:** `2_image_content_moderation.ipynb`

This sample focuses on visual compliance, analyzing user-uploaded images to ensure they meet community guidelines.
*   **Features:**
    *   **Batch Processing:** Iterates through a directory of images.
    *   **Policy Enforcement:** Uses System Instructions to detect NSFW content, hate symbols, or specific visual prohibitions.
    *   **Supported Formats:** PNG, JPEG, WEBP, HEIC.

### 3. Multimodal Asset Tagging
**Notebook:** `3_multimodal_asset_tagging.ipynb`

An advanced sample that demonstrates Gemini's ability to analyze multiple data modalities simultaneously to categorize complex assets (e.g., Game Mods).
*   **Features:**
    *   **Multimodal Input:** Combines **Text** (Markdown descriptions), **Images** (Screenshots), and **Video** (Linked YouTube URLs) into a single context window.
    *   **Taxonomy Generation:** Suggests relevant tags (e.g., `Framework: ESX`, `Type: Vehicle`, `License: Open-Source`) based on a holistic view of the asset.
    *   **JSON Metadata Parsing:** Extracts video links and metadata from local JSON files.