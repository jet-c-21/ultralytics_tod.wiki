# using conda

```bash
conda create -y --name=yolov8-tod-py12 python=3.12
```

install all requirements for `ultralytics` except the main package, ensure we are using the source code in the repo

```bash
conda activate yolov8-tod-py12 && python -m pip install --upgrade pip && pip install ultralytics && pip uninstall -y --no-deps ultralytics
```

or

```bash
conda activate yolov8-tod-py12 && python -m pip install --upgrade pip && pip install ultralytics && pip uninstall -y ultralytics
```


# using `ichase_utils`

## clone repo

```bash
mkdir -p third_party_packages && cd third_party_packages && gh repo clone iCHASE-RD/ichase_utils && \
cd ichase_utils && pip install -r requirements.txt
```
