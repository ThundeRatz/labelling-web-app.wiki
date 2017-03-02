To prepare the YOLO dataset for the neural network to be trained:

1. Make sure you have downloaded the dataset (separated in the folders `images` and `labels`, which must be contained in the same directory). If you haven't, please refer to this wiki's page [Downloading or updating validated dataset](https://github.com/ThundeRatz/labelling-web-app/wiki/Dowloading-or-updating-validated-dataset).
2. Change to `labelling-web-app/scripts`.
3. `./prepare_yolo_dataset.py dir`, given that `dir` is the directory in which the dataset (`images` and `labels` folders) is.

The necessary files to train the neural network will be generated inside the directory provided and a backup folder will also be created. The files generated are:

* `training_list.txt`: a list of the images that will be used for training.
* `validation_list.txt`: a list of the images that will be used for validation.
* `names.txt`: a list of the class names.
* `dataset.data`: a file that contains the number of classes and the paths to the training list, the validation list, the class names list and the backup folder.
