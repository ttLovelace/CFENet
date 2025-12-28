## CFENet：A real-time detection model suitable for infrared fault detection in electrical equipment

## Setup

### Getting Started
Installation (to install pytorch cf. https://pytorch.org/get-started/locally/):
```shell
conda create -n npsr python=3.11
conda activate npsr
pip install torch torchvision torchaudio
```

## Training


usage:
```shell
python trian.py
```

## Visualization

usage:
```shell
python val.py
```
## Datasets

### Infrared Image of Power Equipment Dataset 
You can get the INSULATOR FAULTSDETECTION dataset by filling out the form at:
https://universe.roboflow.com/shanghai-jiao-tong-university-xwhvl/infrared-image-of-power-equipment

### VOC dataset
vim trian.py:
```shell
    model = YOLO('ultralytics/cfg/models/LDA-YOLO.yaml')
    init_seeds(seed=1, deterministic=True)
    model.train(data='ultralytics/cfg/VOC.yaml',
                cache=False,
                imgsz=640,
                epochs=200,
                batch=32,
                close_mosaic=10,
                workers=8,
                device='0',
                optimizer='SGD',
                project='runs/train',
                name='exp',
                seed=1
                )
```

### High voltage defect detection in electrical equipment dataset
Dataset downloadable at:
https://universe.roboflow.com/project-g75uk/high-voltage-defect-detection-in-electrical-equipment

