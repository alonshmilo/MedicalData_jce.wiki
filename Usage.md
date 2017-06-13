### DeepMedic

                 [-h] [-newModel MODEL_CONF] [-train TRAINING_CONF]
                 [-test TESTING_CONF] [-model SAVED_MODEL] [-dev DEVICE]
                 [-pretrained PRETRAINED_MODEL]
                 [-layers LAYERS_TO_TRANSFER [LAYERS_TO_TRANSFER ...]]
                 [-resetOptimizer]

 **-h, --help** show this help message and exit.

 **-newModel MODEL_CONF** Create a new CNN model with model parameters at given config file [MODEL_CONF].

 **-train TRAINING_CONF**  Train a CNN model with training parameters at given config file [TRAINING_CONF].
 This option can follow a [-newModel MODEL_CONF] option, to create a new model and start training it immediately.
 Otherwise, existing model can be specified in the training-config file or by the additional option [-model].

 **-test TESTING_CONF** Test with an existing CNN model. The testing session's parameters should be given in 
 config file [TESTING_CONF].
 Existing model can be specified in the given training-config file or by the additional option [-model].
 This option cannot be used in combination with [-newModel] or [-train].



### Yolo