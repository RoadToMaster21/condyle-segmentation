<div align="center">

# 💥 Segmentation of Condyle

### Deep learning segmentation of the mandibular condyle trained on unilateral TMJ CBCT: morphological assessment and transfer to bilateral scans

[![Paper](https://img.shields.io/badge/📄_Paper-Scientific_Reports_2026-0a7bbc?style=for-the-badge)](https://www.nature.com/articles/s41598-026-84148-0)
[![HuggingFace](https://img.shields.io/badge/🤗_Model-Hugging_Face-FFD21E?style=for-the-badge)](https://huggingface.co/RoadToMaster21/condyle-segmentation)
[![nnU-Net](https://img.shields.io/badge/⚙️_Built_on-nnU--Net_v2-orange?style=for-the-badge)](https://github.com/MIC-DKFZ/nnUNet)

[![DOI](https://img.shields.io/badge/DOI-10.1038%2Fs41598--026--84148--0-blue)](https://doi.org/10.1038/s41598-026-84148-0)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.7-EE4C2C?logo=pytorch&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Duong Phuong Thuy Nguyen\* · Nghiem Vo\* · Khoa Dang Nguyen · Ilwoo Park† · Trang Thi Huyen Tu\*†

<sub>\* Equal contribution  · † Corresponding authors</sub>

</div>

---

## ✨ Highlights

| | |
|:--:|:--|
| 🎯 | **DSC 0.985** · **HD95 0.289 mm** on unilateral test condyles |
| ⚡ | **~8 s** per scan vs. **~566 s** manual, about **70× faster** |
| 🩺 | **κ = 0.955** agreement on morphology (flattening, erosion, osteophyte, bifid) |
| 🔁 | **DSC 0.969** · **HD95 0.754 mm** on bilateral scans, zero retraining |

## 🔬 Results

<div align="center">
<img src="assets/Figure2.jpeg" width="620" alt="3D renderings of predicted condyles across five morphologies">

<sub><b>Fig. 2</b> Representative examples from the unilateral test set showing multi-view 3D overlays of ground truth and predicted condylar segmentations across different condylar shapes. Color intensity reflects the magnitude of spatial discrepancy between the two segmentations, with white indicating minimal difference.</sub>
</div>

## 🚀 Quick start

**1. Install** (Python 3.10, CUDA 12.8)

```bash
pip install -r requirements.txt
```

**2. Download the model** from 🤗 [Hugging Face](https://huggingface.co/RoadToMaster21/condyle-segmentation)

```bash
pip install -U "huggingface_hub[cli]"
huggingface-cli download RoadToMaster21/condyle-segmentation --local-dir ./condyle_model
```

**3. Run inference** with nnU-Net

```bash
nnUNetv2_predict_from_modelfolder -i INPUT_DIR -o OUTPUT_DIR -m ./condyle_model -f all
```

📚 For data format, environment variables, training and all other options, follow the official **[nnU-Net documentation](https://github.com/MIC-DKFZ/nnUNet/tree/master/documentation)**.

## 📬 Contact

The CBCT data cannot be shared publicly because of patient privacy regulations. They are available from the corresponding author on reasonable request. For data requests or questions about the paper, please contact **Trang Thi Huyen Tu**: [trangtu@ump.edu.vn](mailto:trangtu@ump.edu.vn)

## 📖 Citation

```bibtex
@article{nguyen2026condyle,
  title   = {Deep learning segmentation of the mandibular condyle trained on unilateral temporomandibular joint CBCT: morphological assessment and transfer to bilateral scans},
  author  = {Nguyen, Duong Phuong Thuy and Vo, Nghiem and Nguyen, Khoa Dang and Park, Ilwoo and Tu, Trang Thi Huyen},
  journal = {Scientific Reports},
  year    = {2026},
  doi     = {10.1038/s41598-026-84148-0}
}
```

## 🙏 Acknowledgements

Built on [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) (Isensee et al.). Funded by UMP Ho Chi Minh City, IITP & NRF (Korea), Chonnam National University and CNUH Biomedical Research Institute.

<div align="center">

⚠️ *For research use only. Not a medical device.*

⭐ **If this work helps you, please give the repo a star!** ⭐

</div>
