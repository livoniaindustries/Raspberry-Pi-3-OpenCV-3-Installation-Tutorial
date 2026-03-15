# Raspberry-Pi-3-OpenCV-3-Installation-Tutorial
Raspberry Pi 3 &amp; OpenCV 3 Installation Tutorial
This tutorial guides you step by step on how to install **OpenCV 3** on a **Raspberry Pi 3 Model B+** with camera support.

---

## Table of Contents

1. [Update OS System](#update-os-system)  
2. [Install Dependencies](#install-dependencies)  
3. [Install Python 3 and Pip3](#install-python-3-and-pip3)  
4. [Install OpenCV](#install-opencv)  
5. [Extra Dependencies for OpenCV and Camera](#extra-dependencies-for-opencv-and-camera)  

---

## Update OS System

Update your Raspberry Pi system to the latest packages:

```bash
sudo apt-get update
sudo apt-get upgrade
```
Install Dependencies
```
Install essential build tools:

sudo apt-get install build-essential cmake pkg-config
```
Install image and video libraries:
```
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk2.0-dev libgtk-3-dev
sudo apt-get install libatlas-base-dev gfortran
Install Python 3 and Pip3
sudo apt-get install python3-dev
sudo apt-get install python3-pip
```
Install OpenCV
```
pip3 install opencv-python
```
Extra Dependencies for OpenCV and Camera
```
sudo apt-get install libqtgui4
sudo modprobe bcm2835-v4l2
sudo apt-get install libqt4-test
