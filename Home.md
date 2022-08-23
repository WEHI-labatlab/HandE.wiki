## Welcome to the HandE wiki!
This documentation will go through installation and usage of the HandE tool. 

## Aim
The aim of this project is to assist MIBI operators with field of view (FoV) selection based on reference images. Currently, the FOV must be selected directly on the optical image on MIBIcontrol. The limitation of this is that interesting biological features cannot be easily seen on the optical image. A better way of selecting FOVs would be for a pathologist to select regions which are interesting on a H&E image, and transferring those annotations onto the optical image. This is what the HandE GUI achieves. Strictly speaking, the image which the annotations are made on does not have to be a H&E image. We will refer to the image which has the annotations as the reference image. Another feature of the HandE GUI for a given annotation, we are able to tile the annotation into several FOVs and after the scan, we can stitch these FOVs together to create one big image. 

## Method
The HandE GUI expects the annotations made on the reference image to be in **yellow**. This is because the HandE GUI does not use sophisticated object detection, but rather a simple colour threshold to find where the annotations are. There has been talks about making this more robust, eg. being able to import ImageJ annotations, importing coordinates of annotations etc. however, the tool has worked as expected so far and we haven't felt the need to improve this as of now. 

### Creating the reference image
To create the reference image, we need a pathologist to make annotations of interesting areas. This can be done on CaseCenter, QuPath, ImageJ, etc. any image viewing software as long as the annotations made are in **yellow**. 

![Screen Shot 2022-08-23 at 4 50 41 pm](https://user-images.githubusercontent.com/70961284/186090437-9d4bcbf9-f46b-4495-9ece-809dab356a0b.png) 
