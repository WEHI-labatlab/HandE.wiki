## What you will need
This page will outline the software requirements, as well as the files you will need to run the HandE GUI.

## Image requirements
### Creating the reference image
To create the reference image, we need a pathologist to make annotations of interesting areas. This can be done on CaseCenter, QuPath, ImageJ, etc. any image viewing software as long as the annotations made are in **yellow**. Instead of exporting the entire image, just a screenshot will work as well. 

| [[/images/he_image_low_res.png]] |
|:--:|
| <b>Example reference image - a screenshot of CaseCenter</b>|

### Getting the optical image
When you load the slide onto the MIBIscope, on MIBIcontrol, you are able to download the optical image. Download this image. 

| [[/images/optical_image.png]] |
|:--:|
| <b>Example optical image</b>|

## Optical coordinates and SED coordinates
These values must be obtained from the MIBIcontrol when you have loaded your slide. 

## MIBI tracker `dat` file
The user also needs a file which contains the login and password, as well as the MIBI-tracker backend url. The file should end in `.dat`. There is an example file [example_MIBItracker_login.dat](https://github.com/WEHI-labatlab/HandE/blob/main/example_MIBItracker_login.dat)
| [[/images/dat_file_image.png]] |
|:--:|
| <b>Example `dat` file</b>|

You can find the back end URL when you login to MIBItracker, click your profile and click on about
![Screen Shot 2022-11-04 at 10 49 53 am](https://user-images.githubusercontent.com/70961284/199858420-967ffa6b-a680-4748-a3e6-72a9313fff78.png)

Then you should be able to find it under "MIBItracker API"

![Screen Shot 2022-11-04 at 10 51 23 am](https://user-images.githubusercontent.com/70961284/199858480-481c3b27-083a-433b-9e84-0c654f2da223.png)


## Software Requirements
You can run HE_GUI from the command line using Python 3.7 plus all required libraries (see [environment.yml](https://github.com/WEHI-labatlab/HE_GUI/blob/main/environment.yml)).

However, it's more convenient to use Miniconda - a small bootstrap version of Anaconda - instead.

If you have not installed Miniconda for Python 3.7 yet, you can find it here:
> https://docs.conda.io/en/latest/miniconda.html?highlight=3.7#windows-installers

## Installation with Miniconda
Copy this repository onto your local device (extract the ZIP archive if necessary) and navigate to the `HE_GUI` folder using the Anaconda command prompt.

Run Miniconda from the Start Menu and create a new environment for heGUI:
```
conda env create -n heGUI -f environment.yml
```
Now run heGUI using the newly created Anaconda environment:
```
# Windows
conda run -n heGUI .\heGUI\main.pyw

# MacOS, Linux
chmod a+x ./heGUI/main.pyw
conda run -n "heGUI" ./heGUI/main.pyw
```