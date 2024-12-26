# using conda

```bash
conda create -y --name=yolov8-tod-py12 python=3.12
```

# using `ichase_utils`

## clone repo

```bash
mkdir -p third_party_packages && cd third_party_packages && gh repo clone iCHASE-RD/ichase_utils && \
cd ichase_utils && pip install -r requirements.txt
```
