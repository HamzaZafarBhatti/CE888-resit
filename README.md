All the Libraries are loaded.

The code will split the training data to train/validation with 80/20 rule.
The labels will be YOLO formatted and saved as image_name.txt file.


I have created a class with all the methods necessary for training, evaluation and model testing.

While training the data, the best model is saved and validation data is evaluated using the saved model.

The metrics are printed after model is evaluated.

Model is then tested on test data and labels are stored.

After that, all the labels are stored in the test_predictions.json file.
