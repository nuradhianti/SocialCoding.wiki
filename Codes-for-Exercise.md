```
#####################################################################################
# original template code
import cv2
import numpy as np

group = "group1"


image = cv2.imread("images/{}.jpg".format(group))

cv2.imshow("image", image)
cv2.waitKey(0)

#####################################################################################
#####################################################################################
# 1st member code

################################
# 1st commit
################################

# convert to gray-scale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

################################
# 2nd commit
################################

# CLAHE contrast enhancement
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
image_clahe = clahe.apply(gray)

################################
# 3rd commit
################################

# black hair removal
rectKernelBlack = cv2.getStructuringElement(cv2.MORPH_RECT, (15, 15))
blackhat = cv2.morphologyEx(image_clahe, cv2.MORPH_BLACKHAT, rectKernelBlack)
(T, threshBlack) = cv2.threshold(blackhat, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
inpaintedBlack = cv2.inpaint(image, threshBlack, 3, cv2.INPAINT_TELEA)

cv2.imshow("noHair", inpaintedBlack)
cv2.waitKey(0)
cv2.imwrite("out/{}/hairRemoval.jpg".format(group), inpaintedBlack)

#####################################################################################
#####################################################################################
# 2nd member code

################################
# 1st commit
################################

# convert to gray-scale
grayInpaintedBlack = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
(_, thresh) = cv2.threshold(grayInpaintedBlack, 0, 255, cv2.THRESH_BINARY_INV + cv2.THRESH_OTSU)

################################
# 2nd commit
################################

# apply opening
kernel = cv2.getStructuringElement(cv2.MORPH_RECT, (5, 5))
opened = cv2.morphologyEx(thresh, cv2.MORPH_OPEN, kernel)

################################
# 3rd commit
################################

# detect contours in the edge map
cnts = cv2.findContours(opened.copy(), cv2.RETR_EXTERNAL,
                        cv2.CHAIN_APPROX_SIMPLE)
cnts = cnts[1]

# initialize a list for objects areas
roi = np.zeros(opened.shape, dtype="uint8")
shapeArea = []
# loop over the contours
if len(cnts) > 0:
    for c in cnts:
        shapeArea.append(cv2.contourArea(c))

    # grab the index of biggest object
    idx = np.argmax(np.asarray(shapeArea))
    # extract the bounding box ROI from the mask
    (x, y, w, h) = cv2.boundingRect(cnts[idx])
    roi[y:y + h, x:x + w] = opened[y:y + h, x:x + w]
    # roiImage = image[y:y + h, x:x + w]
segmentedImage = cv2.bitwise_and(image, image, mask=roi)

cv2.imshow("Final Image", segmentedImage)
cv2.waitKey(0)
cv2.imwrite("out/{}/segmentation.jpg".format(group), segmentedImage)

#####################################################################################
#####################################################################################
# 3rd member code

################################
# 1st commit
################################

" A function to calculate the a set of key points in an image giving a specific step and radious for each kp"
def dense(image, step, radius):
    # initialize list of keypoints
    kps = []
    # loop over the height and with of the image, taking a `step`
    # in each direction
    for x in range(0, image.shape[1], step):
        for y in range(0, image.shape[0], step):
            # create a keypoint and add it to the keypoints list
            kps.append(cv2.KeyPoint(x, y, radius * 2))

    # return the dense keypoints
    return kps

# get the raw keypoints
img = image
Kps = dense(img, 20, 1)
kpsImage = img.copy()

################################
# 2nd commit
################################

# initialize the list for kps
kps = []
# loop over the raw keypoints
for Kp in Kps:
    # construct a keypoint manually and then update the keypoitns list
    kp = cv2.KeyPoint(x=Kp.pt[0], y=Kp.pt[1], _size=8)
    kps.append(kp)

################################
# 3rd commit
################################

# loop over the keypoints and draw them
for kp in kps:
    r = int(0.5 * kp.size)
    (x, y) = np.int0(kp.pt)
    cv2.circle(kpsImage, (x, y), r, (0, 255, 255), 1)

cv2.imshow("Images", kpsImage)
cv2.waitKey(0)
cv2.imwrite("out/{}/kpsImage.jpg".format(group), kpsImage)

#####################################################################################
```