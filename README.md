<!-- SECOURSES:START -->
<div align="center">

# Textual Inversion: Teach Stable Diffusion a Face, Object or Style

**The official code of Textual Inversion, which teaches a text to image model a new concept from 3 to 5 images. A 72 minute SECourses video shows the training in Automatic1111.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=dNOpWt-epdQ"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [rinongal/textual_inversion](https://github.com/rinongal/textual_inversion)

Textual Inversion learns a new word for something in your pictures, such as your cat, an object or an art style. The image model itself stays frozen, so the result is a small embedding that you use in a prompt. This repository holds the research code by rinongal and the co-authors of the paper.

SECourses added its full tutorial to this copy in January 2023. It trains a face with 10 photos. For newer models SECourses teaches LoRA training instead, and the related posts show how.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=dNOpWt-epdQ"><img src="https://img.youtube.com/vi/dNOpWt-epdQ/maxresdefault.jpg" width="100%" alt="Train a Face Into Stable Diffusion With Just 10 Photos: Textual Inversion Full Tutorial (2023)"></a><br><a href="https://www.youtube.com/watch?v=dNOpWt-epdQ"><b>Train a Face Into Stable Diffusion With Just 10 Photos: Textual Inversion Full Tutorial (2023)</b></a><br><a href="https://furkangozukara.com/videos/how-to-do-stable-diffusion-textual-inversion-ti-text-embeddings-by/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [How to Train a LoRA on a Low VRAM GPU (6 GB and 8 GB)](https://furkangozukara.com/guides/train-lora-on-low-vram-gpu/): Train LoRA on low VRAM GPU cards with 6 GB or 8 GB. See which models and trainers fit, how block swap and FP8 cut VRAM, and how to free VRAM before you start.
- [Image Captioning for LoRA Training: Qwen3-VL vs JoyCaption](https://furkangozukara.com/guides/image-captioning-for-lora-training/): When a trigger word beat captions in our trainings, a CPU-tested free batch captioner, Qwen3-VL vs JoyCaption captions side by side, and Ideogram 4 JSON.
- [AI Model Training Tutorials: LoRA, DreamBooth & Fine-Tuning (Kohya, OneTrainer)](https://furkangozukara.com/playlists/master-stable-diffusion-dreambooth/): Train AI image and video models on your own photos: LoRA training, DreamBooth and full fine-tuning for Stable Diffusion, SDXL, FLUX, Qwen Image, Wan and more.
- [LoRA and Fine-Tuning Training: Kohya, Musubi Tuner, OneTrainer, AI Toolkit](https://furkangozukara.com/topics/lora-training/): Train your own LoRAs and full checkpoints (FLUX, Qwen Image, Wan, SDXL, SD 1.5): 1-click trainer installers, the best configs, full tutorials and our training research.

## 🧩 Related SECourses apps and posts

- **[Musubi Tuner App: 1-Click LoRA & Fine-Tune Training With 435 Presets](https://www.patreon.com/posts/137551634)**: SECourses Musubi Tuner trains LoRAs and full fine-tunes of Qwen Image, Wan 2.2, FLUX 2, Z Image and LTX 2.3 on Windows or cloud GPUs with 435 ready presets. ([guide](https://furkangozukara.com/apps/musubi-tuner-app-1-click-lora-fine-tune-training-with-435-presets/))
- **[Kohya FLUX LoRA Training: Full Tutorial & Configs for Windows & Cloud](https://www.patreon.com/posts/110879657)**: Kohya SS GUI FLUX LoRA training step by step, with the best optimized configs for 4 GB to 48 GB GPUs and a 68 minute Windows tutorial with 74 chapters. ([guide](https://furkangozukara.com/apps/kohya-flux-lora-training-full-tutorial-configs-for-windows-cloud/))
- **[SD 1.5 & SDXL DreamBooth and LoRA Training: Full Newbie Workflow](https://www.patreon.com/posts/98620163)**: Stable Diffusion training workflow for newbies, built from 120+ SDXL and 70+ SD 1.5 trainings: Kohya, regularization images and ADetailer. ([guide](https://furkangozukara.com/apps/sd-1-5-sdxl-dreambooth-and-lora-training-full-newbie-workflow/))

## ❓ Questions and answers

**How many images does Textual Inversion need?**

The paper uses 3 to 5 images of a concept. The SECourses tutorial trains a face with 10 photos.

**What is the difference between Textual Inversion and LoRA?**

Textual Inversion only learns a new word embedding and leaves the model as it is. A LoRA adds small trained weights to the model.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# An Image is Worth One Word: Personalizing Text-to-Image Generation using Textual Inversion

[![arXiv](https://img.shields.io/badge/arXiv-2208.01618-b31b1b.svg)](https://arxiv.org/abs/2208.01618)

[[Project Website](https://textual-inversion.github.io/)]

> **An Image is Worth One Word: Personalizing Text-to-Image Generation using Textual Inversion**<br>
> Rinon Gal<sup>1,2</sup>, Yuval Alaluf<sup>1</sup>, Yuval Atzmon<sup>2</sup>, Or Patashnik<sup>1</sup>, Amit H. Bermano<sup>1</sup>, Gal Chechik<sup>2</sup>, Daniel Cohen-Or<sup>1</sup> <br>
> <sup>1</sup>Tel Aviv University, <sup>2</sup>NVIDIA

>**Abstract**: <br>
> Text-to-image models offer unprecedented freedom to guide creation through natural language.
  Yet, it is unclear how such freedom can be exercised to generate images of specific unique concepts, modify their appearance, or compose them in new roles and novel scenes.
  In other words, we ask: how can we use language-guided models to turn <i>our</i> cat into a painting, or imagine a new product based on <i>our</i> favorite toy?
  Here we present a simple approach that allows such creative freedom.
  Using only 3-5 images of a user-provided concept, like an object or a style, we learn to represent it through new "words" in the embedding space of a frozen text-to-image model.
  These "words" can be composed into natural language sentences, guiding <i>personalized</i> creation in an intuitive way.
  Notably, we find evidence that a <i>single</i> word embedding is sufficient for capturing unique and varied concepts.
  We compare our approach to a wide range of baselines, and demonstrate that it can more faithfully portray the concepts across a range of applications and tasks.

## Description
This repo contains the official code, data and sample inversions for our Textual Inversion paper. 

## Updates
**29/08/2022** Merge embeddings now supports SD embeddings. Added SD pivotal tuning code (WIP), fixed training duration, checkpoint save iterations.
**21/08/2022** Code released!

## TODO:
- [x] Release code!
- [x] Optimize gradient storing / checkpointing. Memory requirements, training times reduced by ~55%
- [x] Release data sets
- [ ] Release pre-trained embeddings
- [ ] Add Stable Diffusion support

## Setup

Our code builds on, and shares requirements with [Latent Diffusion Models (LDM)](https://github.com/CompVis/latent-diffusion). To set up their environment, please run:

```
conda env create -f environment.yaml
conda activate ldm
```

You will also need the official LDM text-to-image checkpoint, available through the [LDM project page](https://github.com/CompVis/latent-diffusion). 

Currently, the model can be downloaded by running:

```
mkdir -p models/ldm/text2img-large/
wget -O models/ldm/text2img-large/model.ckpt https://ommer-lab.com/files/latent-diffusion/nitro/txt2img-f8-large/model.ckpt
```

## Usage

### Inversion

To invert an image set, run:

```
python main.py --base configs/latent-diffusion/txt2img-1p4B-finetune.yaml 
               -t 
               --actual_resume /path/to/pretrained/model.ckpt 
               -n <run_name> 
               --gpus 0, 
               --data_root /path/to/directory/with/images
               --init_word <initialization_word>
```

where the initialization word should be a single-token rough description of the object (e.g., 'toy', 'painting', 'sculpture'). If the input is comprised of more than a single token, you will be prompted to replace it.

Please note that `init_word` is *not* the placeholder string that will later represent the concept. It is only used as a beggining point for the optimization scheme.

In the paper, we use 5k training iterations. However, some concepts (particularly styles) can converge much faster.

To run on multiple GPUs, provide a comma-delimited list of GPU indices to the --gpus argument (e.g., ``--gpus 0,3,7,8``)

Embeddings and output images will be saved in the log directory.

See `configs/latent-diffusion/txt2img-1p4B-finetune.yaml` for more options, such as: changing the placeholder string which denotes the concept (defaults to "*"), changing the maximal number of training iterations, changing how often checkpoints are saved and more.

**Important** All training set images should be upright. If you are using phone captured images, check the inputs_gs*.jpg files in the output image directory and make sure they are oriented correctly. Many phones capture images with a 90 degree rotation and denote this in the image metadata. Windows parses these correctly, but PIL does not. Hence you will need to correct them manually (e.g. by pasting them into paint and re-saving) or wait until we add metadata parsing.

### Generation

To generate new images of the learned concept, run:
```
python scripts/txt2img.py --ddim_eta 0.0 
                          --n_samples 8 
                          --n_iter 2 
                          --scale 10.0 
                          --ddim_steps 50 
                          --embedding_path /path/to/logs/trained_model/checkpoints/embeddings_gs-5049.pt 
                          --ckpt_path /path/to/pretrained/model.ckpt 
                          --prompt "a photo of *"
```

where * is the placeholder string used during inversion.

### Merging Checkpoints

LDM embedding checkpoints can be merged into a single file by running:

```
python merge_embeddings.py 
--manager_ckpts /path/to/first/embedding.pt /path/to/second/embedding.pt [...]
--output_path /path/to/output/embedding.pt
```

For SD embeddings, simply add the flag: `-sd` or `--stable_diffusion`.

If the checkpoints contain conflicting placeholder strings, you will be prompted to select new placeholders. The merged checkpoint can later be used to prompt multiple concepts at once ("A photo of * in the style of @").

### Pretrained Models / Data

Datasets which appear in the paper are being uploaded [here](https://drive.google.com/drive/folders/1d2UXkX0GWM-4qUwThjNhFIPP7S6WUbQJ). Some sets are unavailable due to image ownership. We will upload more as we recieve permissions to do so.

Pretained models coming soon.

## Stable Diffusion

Stable Diffusion support is a work in progress and will be completed soon™.

## Very Detailed Tutorial Video by Using Automatic1111 Web UI Implementation
[![IMAGE ALT TEXT](http://img.youtube.com/vi/dNOpWt-epdQ/0.jpg)](http://www.youtube.com/watch?v=dNOpWt-epdQ "How To Do Stable Diffusion Textual Inversion (TI) / Text Embeddings By Automatic1111 Web UI Tutorial")

## Tips and Tricks
- Adding "a photo of" to the prompt usually results in better target consistency.
- Results can be seed sensititve. If you're unsatisfied with the model, try re-inverting with a new seed (by adding `--seed <#>` to the prompt).


## Citation

If you make use of our work, please cite our paper:

```
@misc{gal2022textual,
      doi = {10.48550/ARXIV.2208.01618},
      url = {https://arxiv.org/abs/2208.01618},
      author = {Gal, Rinon and Alaluf, Yuval and Atzmon, Yuval and Patashnik, Or and Bermano, Amit H. and Chechik, Gal and Cohen-Or, Daniel},
      title = {An Image is Worth One Word: Personalizing Text-to-Image Generation using Textual Inversion},
      publisher = {arXiv},
      year = {2022},
      primaryClass={cs.CV}
}
```

## Results
Here are some sample results. Please visit our [project page](https://textual-inversion.github.io/) or read our paper for more!

![](img/teaser.jpg)

![](img/samples.jpg)

![](img/style.jpg)
