# Traffic_AI

YOLOv5-based automated bounding-box labeling pipeline and training setup for Korean traffic datasets.

## What's Inside

- `autoLabeling.py` / `autoLabelimg_nobase.py`: Automated annotation scripts built on YOLOv5 (`DetectMultiBackend`, letterbox preprocessing, NMS, and IoU overlap checks against existing labels)
- `labelImg/`: LabelImg annotation tooling integration
- `yolov5/`: YOLOv5 inference and training module
- `CUDA 설치 및 YOLOv5 환경 구축.pptx` & `YOLOv5 데이터셋 라벨링 및 학습.pptx`: CUDA environment setup and dataset training guides

## Workflow

1. Configure CUDA and YOLOv5 dependencies following the setup deck.
2. Load trained weights via `DetectMultiBackend` in `autoLabeling.py`.
3. Generate YOLO-format label files while merging and deduplicating against existing boxes using IoU thresholds.
4. Review and refine annotations inside `labelImg`.
