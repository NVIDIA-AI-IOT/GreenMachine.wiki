# Inference

The inference is done on an NVIDIA Jetson TX2 with a TensorRT optimized model. When running GreenMachine, you can rebuild the model with the `--build` flag. Do this if you replace the default model file with your own or if you retrained the existing model with more data.

When you start GreenMachine, you will see the text "Loading..." with "GreenMachine" under it. By default, the loading time should only be a few seconds. If you are rebuilding, it may take up to 5 minutes to optimize the model with TensorRT.