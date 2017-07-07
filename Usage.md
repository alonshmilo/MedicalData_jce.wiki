### DeepMedic

To get to the full code, follow [this](https://github.com/alonshmilo/MedicalData_jce/tree/master/final/DeepMedic). <br>
In the ribDeepMedic/configFiles folder we provide two sets of configuration files.
Firstly, the configuration of a very small network is given in ribDeepMedic/configFiles/tinyCnn/.
This network can be trained within minutes on a CPU. 
We also provide the full configuration of the DeepMedic model in the folder ribDeepMedic/configFiles/deepMedic/.

**TO create a model** :

     ./deepMedicRun -newModel ./examples/configFiles/tinyCnn/model/modelConfig.cfg
This command parses the given configuration file, creates a CNN model with the specified architecture, initializes and saves it.
The folder ./ribDeepMedic/output/ should have been created by the process, where all output is saved.
When the process finishes (roughly after a couple of minutes) a new and untrained model should be saved at 
                 ./ribDeepMedic/output/cnnModels/tinyCnn.initial.DATE+TIME.save.
All output of the process is logged for later reference.
This should be found at:
                 ribDeepMedic/output/logs/tinyCnn.txt.
Please make sure that the process finishes normally, the model and the logs created.
If everything looks fine, briefly rejoice and continue...

**To train the model with the command (replace DATE+TIME):**

     ./deepMedicRun -train ribDeepMedic/configFiles/tinyCnn/train/trainConfigWithValidation.cfg \
     -model ribDeepMedic/output/cnnModels/tinyCnn.initial.DATE+TIME.save

The model should be loaded and training for two epochs should be performed (in tinyCnn).
After each epoch the trained model is saved at ribDeepMedic/output/cnnModels/trainSessionWithValidTinyCnn.
The logs for the sessions should be found in ribDeepMedic/output/logs/trainSessionWithValidTinyCnn.txt.
Finally, after each epoch, the model performs segmentation of the validation images and the segmentation results (.nii files) should appear in ribDeepMedic/output/predictions/trainSessionWithValidTinyCnn/predictions/.
If the training finishes normally (should take 5 mins) and you can see the mentioned files in the corresponding folders, beautiful.

**To test with the trained model (replace DATE+TIME):**

     ./deepMedicRun -test ribDeepMedic/configFiles/tinyCnn/test/testConfig.cfg \
     -model ribDeepMedic/output/cnnModels/trainSessionWithValidTinyCnn/ 
     tinyCnn.trainSessionWithValidTinyCnn.final.DATE+TIME.save

This should perform segmentation of the testing images and the results should appear in ribDeepMedic/output/predictions/testSessionTinyCnn/ in the output folder.
If the testing process finishes normally and all output files seem to be there, everything seems to be working! On the CPU...

Small networks can be run on the cpu.
But 3D CNNs of considerable size require processing on the GPU.
For this, an installation of Nvidia’s CUDA is needed.
Make sure to acquire a version compatible with your GPU drivers.

**Note:** The config files are parsed as python scripts, thus follow python syntax. Any commented-out configuration variables are internally given default values.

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

 **-model SAVED_MODEL** The path to a saved existing cnn model, to train or test with.
  This option can follow a [-train] or [-test] option. Not in combination with a [-newModel].
  If given, this option will overide any "model" parameters given in the train or testing configuration file.

 **-dev DEVICE** Specify the device to run the process on. Values: [cpu] or [gpu] (default = cpu).
 In the case of multiple GPUs, specify a particular GPU device with a number, in the format: gpu2.
 NOTE: For GPU processing, CUDA libraries must be first added in your environment's PATH and LD_LIBRARY_PATH.

 **-pretrained PRETRAINED_MODEL** Use to transfer the weights from a previously trained model to a new model.
 This option must follow a [-newModel] option.
 Usage: ./deepMedicRun -newModel /path/to/model/config -pretrained /path/to/pretrained/model 
 NOTE: By default, parameters are transfered to all layers except the classification layer. Use option [-layers] 
 to manually specify layers to pretrain.

 **-layers LAYERS_TO_TRANSFER [LAYERS_TO_TRANSFER ...]** Use only after a [-pretrained] option.
 Specify to which layers of the new model parameters should be transferred to.
 First layer is 1. Classification layer of original DeepMedic is 11. Same layers from each parallel-pathway will 
 be transfered.
 Usage: ./deepMedicRun -newModel /path/to/model/config -pretrained /path/to/pretrained/model -layers 1 2 3 ...

 **-resetOptimizer** Use optionally with a [-train] command. Does not take an argument.
 Usage: ./deepMedicRun -train /path/to/train/config -resetOptimizer ...etc...
 Resets the model's optimization state before starting the training session (eg number of epochs already trained, 
 current learning rate etc).
 IMPORTANT: Trainable parameters are NOT reinitialized! 
 Useful to begin a secondary training session with new learning-rate schedule, in order to fine-tune a previously 
 trained model (Doc., Sec. 3.2)

### Yolo
To get to the full code, follow [this](https://github.com/alonshmilo/MedicalData_jce/tree/master/final/Yolo). <br>
In order to use Yolo of Darkenet for our project:
- Clone this folder
- Press "make" on ternminal
- Use the right config files using the instructions on darknet website: cfg/bone.cfg, cfg/bone.data, cfg/bone.names
- Use the right weights file (currenty - weights/yolo-bone_10000.weights).