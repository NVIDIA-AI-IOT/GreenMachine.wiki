Here are some examples to help you visualize the setup, along with some snapshots of our development process.

### Green Machine in Action

![People using it in Endeavor](https://i.imgur.com/uRWz3ml.jpg)
![More people using it in Endeavor :)](https://i.imgur.com/ArnUMW2.jpg)

### Demos

![Working - image 1](https://i.imgur.com/CIUXDZt.jpg)

### From Start to Finish

A quick look at our development process, including early hardware setup prototypes and inferencing on inaccurate models. 

![Black cart setup](https://i.imgur.com/KbWrL6E.jpg)

This was our first hardware setup, designed less for stability or aesthetics and more for utility in collecting early data and testing early models. We took advantage of simple office supplies lying around such as rubber bands and empty mouse boxes. In this version, there was no bounding box projection - we tested the model by inferencing and viewing the results on a computer screen.

In our next hardware prototype, we figured out a configuration that allowed us to take in camera input and project the detected bounding boxes directly on to the objects on the cart. This allows an easier user experience, where the user can immediately visualize his or her trash items sorted.

![Final white cart setup](https://i.imgur.com/7AxhNQG.jpg)

The final hardware setup was designed to be entirely modular, carrying all the elements needed to function properly -- camera, projector, and Jetson. We also changed bounding boxes to solid color rectangles for clearer identification and easier use.

![QR-1](https://i.imgur.com/4PdBvwe.png)

To ensure the camera and projector shared the same view, we created calibrate.py, which projects two QR codes in opposite corners of the projector's field of "view." The camera view was then cropped to the same dimensions to align them both and avoid telescoping.








 



