# Introduction to Multi-object Tracking

## Multi-object Tracking Definitions

### Definition of Single Object Tracking

- Single object tracking is a filtering problem. 

- It is defined as: **the sequential processing of noisy sensor measurements to determined the object's state**:
    - Position:
    - Properties that describe its motion
    - Other characteristics of interest
        - e.g. Shape of object or size

[insert image]

### Complication of Filtering problem

A complicated aspect of a filtering problem is that the object's state is neither fully nor directly observed.


### Definition of Multiple Object Tracking

**Is a sequential processing of noisy measurements to determine**:

- the number of dynamic objects and
- each dynamic object's state

MOT have two equally important parts:

1. Determining the number of objects
2. Determining the object states


## Tracking Based on Detections

- Typically MOT is based on sensor detections. 

![Sensor Object Detection](images/001_Intro_to_MOT/tracking_based_on_detection_001.png)

- **NOTES**: 

- **Detectors** work in a single frame of data, that is:

    - Single camera image
    - Single radar scan
    - Single LiDAR scan

- **MOT** algorithm works on detections from multiple frames and these detections are processed sequentially
