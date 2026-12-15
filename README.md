<div align="center" markdown>

# Roadside LiDAR + Camera + Thermal (R-LiViT)

Two point cloud episodes from a roadside sensor mast at urban intersections, day and night, with 3D cuboids, track IDs, and RGB and thermal photo context.

[![GitHub release](https://img.shields.io/github/v/release/supervisely-ecosystem/roadside-lidar-camera-thermal-perception)](https://github.com/supervisely-ecosystem/roadside-lidar-camera-thermal-perception/releases)
[![views](https://app.supervisely.com/img/badges/views/supervisely-ecosystem/roadside-lidar-camera-thermal-perception.png)](https://supervisely.com)
[![downloads](https://app.supervisely.com/img/badges/downloads/supervisely-ecosystem/roadside-lidar-camera-thermal-perception.png)](https://supervisely.com)

![Roadside LiDAR + Camera + Thermal (R-LiViT)](https://raw.githubusercontent.com/supervisely-ecosystem/roadside-lidar-camera-thermal-perception/master/cover.png)

</div>

## Overview

This sample project contains two point cloud episodes recorded by a roadside sensor mast (merged Ouster OS1-64 and RoboSense Bpearl lidar, RGB camera and FLIR thermal camera) at urban intersections in Germany:

- `Sequence 0064 - day, intersection with trams`: 100 lidar frames, 70 tracked objects (33 cars, 22 pedestrians, 7 trams, 5 motorcycles, 3 trucks), RGB and thermal images on 24 frames.
- `Sequence 0038 - night, intersection`: 100 lidar frames, 16 tracked objects (8 pedestrians, 5 cars, 2 motorcycles, 1 truck), RGB and thermal images on 12 frames (frames 2-46).

Every object is a 3D cuboid with a `track_id` tag that keeps its identity across frames: 5,173 cuboids in total. The project has 7 classes: Car, Pedestrian, Cyclist, Motorcycle, Bus, Truck and Tramway. Cyclist and Bus have no objects in these frames.

The images come about every 4th lidar frame, as in the source, so most frames have no image. Each image carries the lidar-to-camera extrinsic matrix and the camera's intrinsic matrix, so the cuboids are projected onto the RGB and the thermal image in the editor. The thermal images are already aligned to the RGB camera and use the same matrices.

Use it to:

- inspect 3D cuboids and track IDs on roadside lidar in the point cloud episodes editor;
- check the labels against two cameras, RGB and thermal, day and night;
- try AI-placed and AI-tracked cuboids on a road user after removing its track.

## How to Use This Project

1. Click **Get project** in the Supervisely Ecosystem.
2. Open a dataset in the 3D point cloud episodes editor.
3. Go to a frame with images (for example frame 80 of the day episode) to see the cuboids on the RGB camera image, and add the thermal camera as a second camera tab.
4. Play the episode to follow each road user by its track ID on the objects timeline.

See the complete workflow in [Roadside LiDAR, Camera and Thermal Annotation with Tracking](https://docs.supervisely.com/use-cases/automotive/roadside-lidar-camera-thermal-perception).

## Download

Download the project in Supervisely format: [project.zip](https://github.com/supervisely-ecosystem/roadside-lidar-camera-thermal-perception/releases/download/v1.0.0/project.zip).

## Dataset Source and License

The data is a subset of **R-LiViT: A LiDAR-Visual-Thermal Dataset Enabling Vulnerable Road User Focused Roadside Perception**, version 1.0, by Jonas Mirlach, Lei Wan, Andreas Wiedholz, Andreas Eich and Hannan Ejaz Keen, published on [Zenodo](https://doi.org/10.5281/zenodo.16356714). It is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Citation:

> Mirlach, J., Wan, L., Wiedholz, A., Eich, A., & Keen, H. E. (2025). R-LiViT: A LiDAR-Visual-Thermal Dataset (Version 1.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.16356714. Paper: arXiv:2503.17122 (ICCV 2025).

Changes:

- Selected frames 0-99 of lidar sequences 0064 (day) and 0038 (night); renamed each sequence to a dataset.
- Converted the merged lidar scans from `.bin` (float32 x, y, z, intensity) to PCD. The points are unchanged.
- Converted the KITTI-style 3D labels to Supervisely 3D cuboids (center, dimensions, rotation around z), one object per track, with the track ID as the `track_id` tag.
- Attached the RGB and thermal images of RGB-T sequences 066-072 (day) and 044 (night) to the nearest lidar frame by timestamp. The image pixels are unchanged; the VOC 2D boxes are not included.
- Replaced the lidar-to-camera extrinsics: the dataset's `lidar_to_rgb` matrix projected about 160 px off the images, so the extrinsics were refined per location with solvePnP from the dataset's own 2D boxes (median reprojection error 8 px for the day location, 2.2 px for the night location).
