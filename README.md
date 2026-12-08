# 🏙️ Place-Pulse-Gaze

The Place-Pulse-Gaze dataset combines street-view images with eye-tracking recordings, individual urban-perception ratings, participant demographics, and model-generated semantic segmentation.

**Paper:** [Modeling Subjective Urban Perception with Human Gaze](https://arxiv.org/abs/2605.00764) — **ACM SIGSPATIAL 2026**.

Urban perception describes how people subjectively evaluate urban environments. Eye movements provide behavioral evidence of the visual attention underlying these judgments. Place-Pulse-Gaze supports research into how gaze and scene representations jointly explain and predict individual perceptions of urban spaces.

---

## 📊 Dataset Statistics

- **96 participants**, **2,213 street-view image IDs**, and **10,223 viewing trials**.
- Each trial links one participant and one image to an eye-tracking recording and perception ratings.
- Ratings cover **safety, wealth, boringness, and preference**, on a **1–5 scale**.
- Stimulus images have a resolution of **1600 × 1100 pixels**.

---

## 🧪 Data Collection and Image Attribution

Street-view images were obtained from [Place Pulse 2.0](https://centerforcollectivelearning.org/urbanperception), introduced by [Dubey et al. (ECCV 2016)](https://doi.org/10.1007/978-3-319-46448-0_12). Images were upsampled, and the bottom 100 pixels containing the Google logo were cropped from the experimental stimuli to reduce the logo's potential influence on participants' visual attention during eye tracking.

**Imagery attribution:** [Google Street View](https://www.google.com/streetview/), obtained via Place Pulse 2.0. Imagery copyright remains with Google and the respective imagery providers.

Participants viewed each image for **7 seconds**, with gaze recorded using a **Tobii Pro Spectrum at 600 Hz**, and then provided ratings. The distributed gaze files include processed coordinates and I-DT event labels. Semantic masks were generated using [Mask2Former with a Swin-Large backbone trained on Cityscapes](https://huggingface.co/facebook/mask2former-swin-large-cityscapes-semantic).

---

## 📦 Download and Files

**Dataset:** [Download on Hugging Face](https://huggingface.co/datasets/Lin102/Place-Pulse-Gaze).

CSV metadata and the questionnaire are provided directly; the four data folders are distributed as separate ZIP archives. After extraction, the dataset contains:

| File or directory | Contents |
| --- | --- |
| `manifest.csv` | One row per trial: sample, image and participant IDs, relative file paths, and ratings. |
| `images/` | Street-view stimulus images (`.jpg`). |
| `gaze/` | Per-trial `.npz` files containing `gaze_visual_coords`, `gaze_image_coords`, `gaze_ts`, and `gaze_event_type`. |
| `participants.csv` | Demographics and original `tipi_01`–`tipi_10` responses; multi-select fields use JSON arrays. |
| `demographics_questionnaire.txt` | Questionnaire items and response scales. |
| `semantic_seg_result/` | Predicted semantic masks: `(1100, 1600)` arrays, `uint8`, with model label IDs `0–18` as listed below. |
| `semantic_seg_result_vis/` | Image–segmentation comparison figures for visual inspection. |

The semantic label IDs follow the model's `id2label` mapping:

| ID | Semantic class |
| --- | --- |
| 0 | road |
| 1 | sidewalk |
| 2 | building |
| 3 | wall |
| 4 | fence |
| 5 | pole |
| 6 | traffic light |
| 7 | traffic sign |
| 8 | vegetation |
| 9 | terrain |
| 10 | sky |
| 11 | person |
| 12 | rider |
| 13 | car |
| 14 | truck |
| 15 | bus |
| 16 | train |
| 17 | motorcycle |
| 18 | bicycle |

---

## ⚖️ License and Ethics

The human study for eye-tracking data collection was approved by the **ETH Zurich Ethics Commission**. Participant records use pseudonymous identifiers.

**Newly collected data:** the release license for gaze, ratings, and participant metadata remains to be specified, consistent with the approved participant-sharing scope.

**Upstream license reference:** the [Place Pulse code repository](https://github.com/CenterForCollectiveLearning/Place-Pulse#license) lists [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

**Segmentation model:** pretrained-weight terms are documented in the [Mask2Former model zoo](https://github.com/facebookresearch/Mask2Former/blob/main/MODEL_ZOO.md#license).

---

## 📚 Citation

If you use Place-Pulse-Gaze, please cite:

```bibtex
@misc{che2026modelingsubjectiveurbanperception,
      title={Modeling Subjective Urban Perception with Human Gaze},
      author={Lin Che and Xi Wang and Marc Pollefeys and Konrad Schindler and Martin Raubal and Peter Kiefer},
      year={2026},
      eprint={2605.00764},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2605.00764},
}
```

Please also acknowledge the source imagery dataset:

Abhimanyu Dubey, Nikhil Naik, Devi Parikh, Ramesh Raskar, and César A. Hidalgo. 2016. [Deep Learning the City: Quantifying Urban Perception at a Global Scale](https://doi.org/10.1007/978-3-319-46448-0_12). ECCV, pp. 196–212.

Original imagery service: Google. [Google Street View](https://www.google.com/streetview/).
