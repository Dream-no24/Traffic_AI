# Traffic_AI

YOLOv5-based automated bounding-box labeling pipeline and training setup for Korean traffic datasets.

[![Traffic AI Auto-Labeling Demo](https://img.youtube.com/vi/LH2aDthfrmM/hqdefault.jpg)](https://www.youtube.com/watch?v=LH2aDthfrmM)

Demo video: [Traffic AI 오토라벨링 (YouTube)](https://www.youtube.com/watch?v=LH2aDthfrmM)

## What's Inside

- `autoLabeling.py` / `autoLabelimg_nobase.py`: Automated annotation scripts built on YOLOv5 (`DetectMultiBackend`, letterbox preprocessing, NMS, and IoU overlap checks against existing labels)
- `labelImg/`: LabelImg annotation tooling integration
- `yolov5/`: YOLOv5 inference and training module
- `CUDA 설치 및 YOLOv5 환경 구축.pptx` & `YOLOv5 데이터셋 라벨링 및 학습.pptx`: CUDA environment setup and dataset training guides
