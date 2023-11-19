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

![sequence](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/c2242091-3c3b-4d34-ad55-04188a1b3920)

## Another example

