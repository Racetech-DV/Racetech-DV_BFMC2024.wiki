# Idea
* **Input is something like this. What we want now from this image is marking of the lane that the car is currently in and no more.**

![image](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/9ae70aca-2b39-43e4-8fc5-9b80fba82af0)

* **First we process the image by cropping and resizing it. Then we apply edge detection and skeletonize image (thin edges to 1 pixel width). Output looks like this (original size)**

![processed](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/e0b74f42-25ea-4f63-b7bf-09251ee71522)

* **That's already much better. Now we see clear pixel sequences on the image. We have to understand what pixel sequences on this image are right lane marking and what are left lane marking. First we detect all approximate lines using Hough algorithm. Outputs looks like this:**

![lines](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/9239f377-a1ff-40bd-a73a-68520a4808b1)

* **Each lane marking is a sequence of the detected lines in the bottom-to-top order. Considering this example:**

![lines_sequence](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/391e510b-cc3d-48f4-9b96-33557f3984f6)

* **Thus following approach is justified:**
> * Find first line in the sequence
> * Find next line using following criteria:
> > * Start or end of this "next_line" lie in some rectangular area around "current_line":
> > * Slope of "next_line" does not differ significantly from "current_line":

# "Main" function is `understanding_lanes()`. 
Input is camera image 

![760](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/ca709461-f573-4bcd-9b09-43069d9411ad)

can output angle for front wheels to keep in lane, position of stopping and parking lanes on the image (if given).  
```
def understanding_lanes(img):
    img = process_img(img)
    mid_row, stop_lane_frame = find_stopping_lane(img)
    left_lane, right_lane, lanes_frame = find_lanes(img[mid_row:img.shape[0],:]) # left_lane, right_lane are list of lines.
                                                         # each line is list [x1,y1,x2,y2]
    lane_keeping_angle = give_lane_keeping_angle(mid_row, left_lane,  right_lane, lanes_frame)
    park_lane_frame = find_park_lane(img)
    #(find_distance(5, STOP_LINE))
    return lanes_frame
```
1. First function `process_img()` outputs skeletonized image after applying edge detection to resized and cropped image. 
1. Second function seeks for stopping line `find_stopping_lane()` in the processed image.
1. Third function `find_lanes()` seeks for white left and right markings of the lane. (most interesting, others analogue)
1. todo

# `find_lanes()`

Input:

![processed](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/bf674be6-7018-4940-880f-cd75a15e0e08)

Output:

![output](https://github.com/Racetech-DV/Racetech-DV_BFMC2024/assets/118998605/4bce5289-670e-422f-b864-190841774047)

## Block-wise explanation

### Hough lines
```
lines = cv2.HoughLinesP(img, 1, np.pi / 180, threshold=4, minLineLength=10, maxLineGap=5)
if lines is None:
    return img
lines = lines[:,0].tolist()
order_lines(lines)
```
* **Function `cv2.HoughLinesP(img, 1, np.pi / 180, threshold=4, minLineLength=10, maxLineGap=5)` detects pixel sequences on the binary image that form an approximate line.**
* **Following code is solely technical**
### Find left lane
```
left_lane = find_left_lane(lines, LEFT_REGION, img)
right_lane = find_left_lane(lines, RIGHT_REGION, img)
if len(left_lane)==0:
    left_lane = None
if len(right_lane)==0:
   right_lane = None
```