# Current plan:

* Because the ellipse detector requires OpenCV 2.4 but most of the object detection programs require OpenCV 3 or greater, I am going to try setting up the mirror detector in a Docker container and exposing it to the ellipse detector over a local IP.
* depending on how this goes, I may also move the ellipse detector to a Docker container to simplify further setup
* what I don't currently know is how this will work if I later move to running the containers on a raspberry pi
    * it looks like it's possible to [build and run ARM containers on x86](https://ownyourbits.com/2018/06/27/running-and-building-arm-docker-containers-in-x86/) so I may try to do this from the start and that way I can natively move these over to the RPi
    * it also looks like next week, [Docker is going to release native support for building ARM containers on desktops](https://techcrunch.com/2019/04/24/docker-partners-with-arm/). What luck! I may try building this for x86 right now and rebuilding it for ARM next week when the developer preview is released.

# Helpful links

## Identifying mirrors to pipe into the ellipse detector

* [divide up the images so I can train a classifier on the mirrors](https://graphicdesign.stackexchange.com/questions/58217/photoshop-how-to-crop-multiple-selection-and-save-into-separated-images)
* [image recognition and object detection](https://www.learnopencv.com/image-recognition-and-object-detection-part1/)

## Segment the window sections in an image

* [detect lines in an image](https://stackoverflow.com/questions/16665742/a-good-approach-for-detecting-lines-in-an-image)
* [morphological skeletons](http://felix.abecassis.me/2011/09/opencv-morphological-skeleton/)
* [HoughLines documentation](https://docs.opencv.org/2.4/modules/imgproc/doc/feature_detection.html?highlight=houghlinesp#houghlinesp)
* [detect lines of a specific color](https://stackoverflow.com/questions/35866411/opencv-how-to-detect-lines-of-a-specific-colour)
* [what is HSV colors?](https://www.lifewire.com/what-is-hsv-in-design-1078068)
* [edge/border detection based on colors](https://stackoverflow.com/questions/29156091/opencv-edge-border-detection-based-on-color)
* [how to detect horizontal/vertical lines](https://stackoverflow.com/questions/39752235/python-how-to-detect-vertical-and-horizontal-lines-in-an-image-with-houghlines-w)
* [how to remove unwanted lines](https://stackoverflow.com/questions/22898996/how-to-remove-unwanted-lines-noise-in-opencv)
* [erode filter](https://opencv-cpp.blogspot.com/2016/11/erode-filter-effect-on-image.html)
* [eroding and dilation example](https://docs.opencv.org/2.4/doc/tutorials/imgproc/erosion_dilatation/erosion_dilatation.html)




