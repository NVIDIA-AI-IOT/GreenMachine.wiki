# Training a New Custom Multi-Class Object Detection Model in TensorFlow

*This documentation uses TensorFlow 1.8 and the TensorFlow models respository from July 26, 2018.*

### Create and Format a Custom Dataset
 1. Take pictures of the objects the model needs to be trained for.
 2. Label images of each class accordingly.
    * If you are looking for a labeler, you can use [XLT](https://github.com/NVIDIA-Jetson/GreenMachine/tree/master/XLT), which returns data in Kitti format.
 3. Split the dataset of images and labels into training and testing folders.
    * The majority of images should be in training, usually between seventy to eighty percent of the dataset. We used a ratio of 70/30.
 4. Use the [kitti-to-tfrecord.py](https://github.com/NVIDIA-Jetson/GreenMachine/blob/master/XLT/kitti-to-tfrecord.py) script to convert the training dataset to TFRecord format, which is compatible with TensorFlow.
    * On line 94, set ```data_path``` to the correct path to the train directory.
    * On line 107, set ```saveas_filename``` to ```train.tfrecords```.
 5. Repeat step 4 for the test dataset, setting ```saveas_filename``` to ```test.tfrecords```.
 6. Create a .pbtxt label map file that lists the classes in the model as follows:
 ```
 item {
     id: 1
     name: cup
 }
 item {
     id: 2
     name: rutensil
 }
 ```

 ### Create and Train an Object Detection Model
 1.  Clone this repository:
 ```bash
  git clone https://github.com/tensorflow/models.git
 ```
 2. Follow [this tutorial](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md) for proper installation of TensorFlow and its dependencies.
 3. In the ```models/research``` directory, add the training and testing TFRecord files.
 4. In the ```models/research/object_detection/data``` directory, add the custom label map for the dataset.
     * If you choose to train your network from EnviroNet, add the custom label map for trash (found at the end of this wiki).
 5. Enter the ```models/research/object_detection/samples/configs``` directory to choose the configuration to train the model with and download the corresponding model checkpoint files from the [TensorFlow Object Detection Zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md). *EnviroNet was trained from SSD MobileNet V1 Coco.*
    * While it is optional to use a pre-made configuration file, it is recommended as it makes training a custom model more straightforward. If you choose to create a new configuration file for your model, follow this [TensorFlow tutorial](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/configuring_jobs.md).
 6. In the configuration file, search for all instances of ```PATH_TO_BE_CONFIGURED``` and set the paths accordingly for the model checkpoint file, the training and test TFRecord files, and the label map file.
     * If you are training from EnviroNet, the model checkpoint file path should link to the [latest EnviroNet model checkpoint files](https://github.com/NVIDIA-Jetson/GreenMachine/tree/master/models/LunchNet), instead of the checkpoint files downloaded from the TensorFlow Object Detection Zoo.
 7. Set ```num_classes``` to the number of classes your custom model is training for.
     * If you are training from EnviroNet, the number of classes should be 9.
 8. Set ```num_steps``` to the number of steps you want to train the model for.
    * If you are familiar with training in epochs, note that the number of steps in one epoch is the total number of images in the dataset divided by the batch size.
 9. You can add to, change, or remove the data augmentation options based on what works best for your model (this requires experimentation).
    * If you choose to add more data augmentation, [see this file](https://github.com/tensorflow/models/blob/master/research/object_detection/protos/preprocessor.proto) for the available augmentation options.
    * Note that EnviroNet has been trained with the ```random_horizontal_flip``` and ```random_vertical_flip``` augmentation options enabled.
 10. In the ```exponential_decay_learning_rate``` section, you can change the ```initial_learning_rate``` and ```decay_steps``` through experimentation.
 11. Move back into the ```models/research``` directory and create a new directory to which you can save the training checkpoints.
 12. Run the following command before training (unless you've added this to your ~/.bashrc file already):
 ```bash
# From tensorflow/models/research/
$ export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim
```
 13. When you are ready to train the model:
 ```bash
 # From tensorflow/models/research/
 python object_detection/model_main.py \
 --pipeline_config_path=${PIPELINE_CONFIG_PATH} \
 --model_dir=${MODEL_DIR} \
 --num_train_steps=${NUM_TRAIN_STEPS} \
 --num_eval_steps=${NUM_EVAL_STEPS} \
 --alsologtostderr
 ```
 ${PIPELINE_CONFIG_PATH} should point to the configuration file edited in step 6. The ${MODEL_DIR} should point to the folder created in step 11. ${NUM_TRAIN_STEPS} and ${NUM_EVAL_STEPS} should equal the number of the steps the model should be trained and evaluated for, respectively.

______

### trash_label_map.pbtxt
```
item {
  id: 1
  name: 'cup'
}

item {
  id: 2
  name: 'rutensil'
}

item {
  id: 3
  name: 'tutensil'
}

item {
  id: 4
  name: 'container'
}

item {
  id: 5
  name: 'plate'
}

item {
  id: 6
  name: 'paper'
}

item {
  id: 7
  name: 'stick'
}

item {
  id: 8
  name: 'bottle'
}

item {
  id: 9
  name: 'wrapper'
}

```
An example of our loss graphs:
![Loss](https://i.imgur.com/FsX0ybW.png)