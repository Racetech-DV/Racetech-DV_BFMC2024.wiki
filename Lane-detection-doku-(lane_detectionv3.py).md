## Run this example 
1. Clone [https://github.com/Racetech-DV/Datasets](https://github.com/Racetech-DV/Datasets)
1. Go to Camera/OurTestMaterial/For Wiki
1. Run `lane_detectionv3.py`
1. To view another example, navigate to the bottom of `lane_detectionv3.py` and change this string `imgpath = os.path.abspath(os.path.join(os.getcwd(), '..', 'Test_13_02_23_Frames/0.jpg'))`
1. All generated images are saved in the For Wiki/ Folder

## Idea
* **Input is something like this. What we want now from this image is marking of the lane that the car is currently in and no more.**

![740](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/e598622f-3b25-4416-84d7-90430b51fdb1)

* **First we process the image by cropping and resizing it. Then we apply edge detection and skeletonize image (thin edges to 1 pixel width). Output looks like this (original size)**

![processed](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/c82e07ba-0086-460d-9159-97916b48cc31)

* **That's already much better. Now we see clear pixel sequences on the image. We have to understand what pixel sequences on this image are right lane marking and what are left lane marking. First we detect all approximate lines using Hough algorithm. Outputs looks like this:**

![lines](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/9239f377-a1ff-40bd-a73a-68520a4808b1)

* **Both left and right lane markings is a sequence of the detected lines in the bottom-to-top order. Considering this example:**

![lines_sequence](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/391e510b-cc3d-48f4-9b96-33557f3984f6)

* **Thus following approach for finding left lane marking is justified: (finding right lane marking only differs in finding first_line)**
> * Find first line in the sequence using following criteria:
> > * "start_line" starts in the left half of the image
> > * "start_line" starts in the bottom of the image
> > * "start_line" of the right lane marking cannot start to near to the "start_line" of the left lane marking and vice versa
> > * there are not too much white pixels around it (because there is black matte around it)
> * Add it to the sequence and name "current_line"
> * Find next line using following criteria (potential line should satisfy all of them):
> > * "next_line" ends higher than "current_line"
> > * "next_line" starts no more than 5 pixels higher than "current_line" ends
> > * distance between the end of "current line" and "next_line" is <= 13 pixels
> > * slopes of both lines do not differ significantly
> * Add this "next_line" to the sequence and name it "current_line"
> * Find next line again. When algortihm terminates, all the lines in the sequence are lines that form a left (or right) lane marking.

* **Here is shown sequences of lines regarding the example (from  dark to bright):**

![sequence](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/14c34676-4d13-4e46-b777-0c0c44e798f4)

* **Output. Here left marking is blue, right marking is green:**

![output](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/8bab4d35-fc8a-40ab-82ae-dad76eddf209)


## Another example

* **Input**
![900](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/e3a9d1a3-570b-4333-968a-3a67db8720cc)
* **Processed**
![processed](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/732f246b-62f5-4067-8a41-d78210afb413)
* **Lines**
![lines](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/ee6e4160-3d74-4d69-9045-e889cdb85148)
* **Sequence**
![sequence](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/7e588b13-4e69-4be1-ab37-86e2a3b08dd5)
* **Output** 
![output](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/6753b5c3-354f-493c-b53f-d33195242baa)

