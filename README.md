<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Daud Shah, Computer Vision Engineer and AI Researcher">
</picture>
</p>

<p align="center">
  <a href="https://daud-shah.github.io"><img src="https://img.shields.io/badge/Portfolio-1f62d0?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/daud-shah40"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://huggingface.co/daudshah"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://orcid.org/0009-0005-3151-1713"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=black" alt="ORCID"></a>
  <a href="mailto:sdaud4214@gmail.com"><img src="https://img.shields.io/badge/Email-e0620a?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I train and test computer vision models, mostly for medical images and video. I work as an AI Project Assistant at CAI Lab, UET Mardan, and hold a BS in Computer Science (AI specialization) from the University of Agriculture, Peshawar.

When I compare models, I give them the same data split and the same training budget, then report what came out. In two benchmarks so far, the newer YOLO26 did not beat YOLO11 on accuracy, and both write-ups say so.

I am open to research collaboration and graduate study in medical imaging and video understanding.

## Selected work

<a href="https://huggingface.co/spaces/daudshah/yolo26-visdrone-demo"><img src="assets/visdrone-demo.gif" width="100%" alt="Drone photo of a public square, alternating between the input and the YOLO26n output with green boxes around pedestrians"></a>

YOLO26n running on CPU: 42 objects found in this image in 72.5 ms. [Try it on your own image](https://huggingface.co/spaces/daudshah/yolo26-visdrone-demo).

| Project | What I measured |
|---|---|
| **[YOLO26 vs YOLO11 on drone images](https://github.com/daud-shah/yolo26-vs-yolo11-visdrone)**<br>Small-object detection on VisDrone | YOLO11n: 0.158 mAP50-95, 12.1 FPS on CPU<br>YOLO26n: 0.145 mAP50-95, 14.3 FPS on CPU |
| **[Pose and action recognition](https://github.com/daud-shah/YOLO26_Pose_Action_Recognition_project)**<br>YOLO26-pose, ByteTrack and an LSTM in one video pipeline | 39.1 FPS end to end at 1280×720 on one T4<br>80.02% test accuracy on Penn Action, 15 classes |
| **[Polyp segmentation](https://github.com/daud-shah/Polyp-Segmentation-YOLO26-seg-vs-YOLO11-seg-on-Kvasir-SEG)**<br>Colonoscopy images from Kvasir-SEG ([demo](https://huggingface.co/spaces/daudshah/kvasir_yolo11_seg-models_SDK)) | YOLO11n-seg: 0.790 mask mAP50-95<br>YOLO26n-seg: 0.777, mean of 2 seeds each |
| **[Smart document extraction](https://github.com/daud-shah/Smart-Document-Extraction)**<br>Receipts and invoices to JSON, CSV, Excel, Word or PDF | 0.971 entity F1 on CORD v2 ([LayoutLMv3](https://huggingface.co/daudshah/layoutlmv3-cord-receipts))<br>0.735 mAP50 for page layout ([YOLO26](https://huggingface.co/daudshah/yolo26-doclaynet-layout)) |
| **[Chest X-ray with reports](https://github.com/daud-shah/Explainable-Multimodal-Medical-Diagnosis-using-IU-X-Ray-)**<br>ViT and Bio-ClinicalBERT on IU X-Ray, 14 labels | 0.862 mean AUC with image and report<br>0.859 report only, 0.590 image only |

More: [Pakistani license plates](https://github.com/daud-shah/pakistani-license-plate-detection), [aircraft tracking](https://github.com/daud-shah/Aircraft-detection-and-tracking), [pothole detection](https://github.com/daud-shah/Pothole-Detection-using-YOLOv11), [breast ultrasound segmentation](https://github.com/daud-shah/Breast_Ultrasound_Tumor_Segmentation_yolov8-model-full-project)

## Papers

**Published**

- [An Intelligent Intrusion Detection System Using Ensemble Learning for Ultra-Dense IoT Networks](https://core.ac.uk/outputs/673418188). Co-author. International Journal of Innovations in Science & Technology, 7(3), 2025.
- [Fixed Versus Passive Processing-Time Estimates for Edge Task Offloading Under Sustained Server Slowdown](https://jmliaih.notationpublishing.com/1). Co-author. Journal of Machine Learning Innovations and Artificial Intelligence Horizons, 2026.

**In progress**

- DAUD-NET v2, efficient video action recognition. 97.62% on UCF-101 at 71 GFLOPs. Submitted.
- Data scarcity in breast ultrasound video classification. Sole author. Manuscript ready.
- Multi-disease retinal screening from paired fundus images. First author. In revision.
- Multimodal chest X-ray classification. First author. In revision.

## Tools

**Modeling**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square&logo=paddlepaddle&logoColor=white)

**Data and demos**<br>
![Roboflow](https://img.shields.io/badge/Roboflow-6706CE?style=flat-square&logo=roboflow&logoColor=white)
![CVAT](https://img.shields.io/badge/CVAT-3D3D3D?style=flat-square)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Experience

- **AI Project Assistant**, CAI Lab, UET Mardan. Nov 2026 to present.
- **Computer Vision Engineer**, CCRIPT Agency, Islamabad. 2026.
- **Computer Vision Engineer**, Neuralogic, remote. 2026.
- **AI and Computer Vision Intern**, NCAI Lab, UET Peshawar. Nov 2024 to Jan 2026.

## Activity

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/contributions-dark.svg">
  <img src="assets/contributions-light.svg" width="100%" alt="GitHub contributions over the last year">
</picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
    <img src="assets/stats-light.svg" alt="GitHub commit, pull request and issue totals">
  </picture>
</p>
