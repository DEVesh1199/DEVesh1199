# Devesh Kumar

**Computer Vision Engineer @ Bharat Electronics Limited (Ministry of Defence)**<br>
Edge AI on NVIDIA Jetson · Object Detection · Segmentation · Geospatial AI

I build vision models that run in the real world, not just in notebooks. For 2.5 years I've developed defense-grade AI perception for drones and UGVs at BEL, taking models from annotation and training to optimized deployment on NVIDIA Jetson with TensorRT. Before that I spent 2+ years at Accenture building API performance analytics and automation.

## What I work on

- **Object detection:** YOLOv8, including a dual-head YOLOv8n design for adding new classes without full retraining
- **Segmentation:** SegFormer, U-Net++, FastSAM (point-prompted building footprints)
- **3D and depth:** Intel RealSense stereo depth, monocular depth estimation
- **Geometry:** image registration, mosaicking and geo-referencing (SIFT/ORB, RANSAC, homography)
- **Remote sensing:** Sentinel-2 time series, NDWI, change analysis
- **Edge deployment:** ONNX, TorchScript, TensorRT, CUDA, Docker on Jetson

## Featured project: Glacial lake change monitoring with Sentinel-2

An 8-stage pipeline that detects glacial lakes in Arunachal Pradesh and measures their area at 10 m across 11 monsoon seasons (2016–2026), covering 10,144 km².

- Streams cloud-optimized GeoTIFFs instead of downloading 2,375 scene-dates
- 1,350 lakes detected; water measured with NDWI, adaptive Otsu thresholding and connected components
- Quality-control checks for shadow, haze and ice raised R² against a reference inventory from 0.95 to 0.99
- Validated: 96/96 inventory lakes ≥ 2 ha and 27/27 Central Water Commission lakes detected; area R² ≥ 0.99

## Tech stack

- **CV / ML:** Python · PyTorch · TorchVision · TensorFlow · OpenCV · scikit-learn · YOLOv8 · SegFormer · FastSAM · Deep SORT
- **Geospatial:** GDAL · Rasterio · GeoPandas · QGIS · STAC · Sentinel-2
- **Deployment:** NVIDIA Jetson · TensorRT · ONNX · TorchScript · CUDA · Docker · Git · Ubuntu
- **Data:** Label Studio · Roboflow · FiftyOne

## Connect

[LinkedIn](https://www.linkedin.com/in/devesh-kumar-667006148) · kumar.devesh1818@gmail.com

Open to Computer Vision, ML Engineering and Geospatial AI roles.
