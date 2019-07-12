Welcome to the lionfish_classification wiki!
Inside the folder that holds your project create subdirectories with the following structure:
+ annotations: contains the xml files in PASCAL VOC format
+ data: contains the input file for the TF object detection API and the label files (csv)
+ images: contains the image data in jpg format
+ training: contains the pipeline configuration file, frozen model and labelmap
- a few handy scripts: generate_tfrecord.py is used to generate the input files
for the TF API and xml_to_csv.py is used to convert the xml files into one csv
- a few jupyter notebooks: draw boxes is used to plot some of the data and
split labels is used to split the full labels into train and test labels
Run LabelImg on dataset, download any number of images you want to annotate and place them in the images folder. When you annotate the images make sure the annotations go into the correct folder. See the following tutorial for help: https://www.youtube.com/watch?v=K_mFnvzyLvc
https://www.youtube.com/watch?v=JR8CmWyh2E8
Once the images are labelled, you will have the execute a series of commands.
Run the following files in order after annotating images:
Split_labels.ipynb (if you are trying to create a test class)
python xml_to_csv.py
python generate_tfrecord.py
python Train.py with conditionals (inside object/legacy dir)
python export_inference_graph.py (creates inference graph that you can use)
To run on a video run object_detector_app.py (need to edit the name of video file)
Since object detection file takes too long to run on mp4 files you will need to record via the windows Game Bar (windows key + G)
To speed the video up use Windows MovieMaker OR https://www.kapwing.com/editor/video-speedxd

NEED the following folders to train:
Data
Images
Training (with config file and pbtxt file)


Fine tuning model
https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md

