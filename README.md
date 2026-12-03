# dl_cheatcodes

yolo
https://colab.research.google.com/drive/1Y-_5IEGjK-ZLhQgJgFgD0tyFEq2RvAoG?usp=sharing

loan prediction mlp
https://colab.research.google.com/drive/1ulyUuOXpynUMi6EYoM82INDF2lINSELz?usp=sharing


lime and shaply
https://colab.research.google.com/drive/1ltvhswLRuRPC6I-SXFyMcy1VztJEnc4O?usp=sharing


rnn, lstm , gru, bi directional
https://colab.research.google.com/drive/13p2tZ_egcjReggMpG72V713cm3ew5ikW?usp=sharing


alexnet
https://colab.research.google.com/drive/16x-6ZD_5f8yy1ncJrv0EFBKsmsseWw-w?usp=sharing

vgg 16
https://colab.research.google.com/drive/1lcMLA478txdK-gp-KN_TxyUaf0szWYRA?usp=sharing


resnet
https://colab.research.google.com/drive/1Dkx6-FYAPVG8_ozSrdRD4cQ_jaEqRbuj?usp=sharing


gan pret
https://colab.research.google.com/drive/1uxjHTL-DRLDC3UJQ_qFsGMxuwhRnuVWU?usp=sharing

gann
https://colab.research.google.com/drive/1MTvoZZ3zKWuj-w6zb8LtaZLihEDafN3X?usp=sharing

Instructions for Deep Learning Practical Examination
Dear Students,
The Deep Learning Practical Examination will be based on the 10-12 problem statements discussed and shared during the practical sessions.[excluded tic tac toe] . You are expected to understand the implementation, execution, and application of the concepts covered in each problem statement rather than simply memorising the code.
Please follow the guidelines below while preparing for the examination.
1. Expected Question Format
Questions will generally be based on the given problem statements and may be presented in the following format:
1.	Problem Understanding: Identify the objective of the given problem statement and the Deep Learning technique/model required.
2.	Dataset Selection and Loading: Identify the appropriate dataset and load it using the correct source or library.
3.	Data Preprocessing: Perform necessary operations such as handling missing values, normalization, reshaping, encoding, and train-test splitting.
4.	Model Development: Design and implement the appropriate neural network architecture, such as ANN, CNN, RNN, LSTM, GRU, GAN, or YOLO, depending on the problem.
5.	Model Compilation and Training: Select suitable activation functions, loss functions, optimizers, batch size, and epochs.
6.	Model Evaluation: Evaluate the model using appropriate performance metrics such as accuracy, precision, recall, F1-score, loss, or prediction error.
7.	Output and Interpretation: Display the results using suitable graphs, tables, predictions, or visualizations and explain the observations.
2. Dataset Access and Loading
You must understand how to access and load datasets. Depending on the problem statement, datasets may be accessed through:
•	TensorFlow/Keras: Built-in datasets such as MNIST, Fashion-MNIST, and IMDB.
•	Scikit-learn: Built-in datasets such as Iris, Breast Cancer, and California Housing.
•	Official Dataset Websites: UCI Machine Learning Repository, Kaggle, and other authentic dataset sources.
•	External Dataset Files: CSV files, image folders, or other files uploaded to Google Colab.
You should know the basic dataset-loading commands, how to inspect the dataset, and how to identify its input features and target labels.
For example:
•	MNIST: tensorflow.keras.datasets.mnist
•	Fashion-MNIST: tensorflow.keras.datasets.fashion_mnist
•	IMDB: tensorflow.keras.datasets.imdb
•	Iris: sklearn.datasets.load_iris()
Important: Do not assume that every dataset is available directly through Keras or TensorFlow. Some datasets must be downloaded from their official sources or uploaded manually.
3. Expected Execution and Output
While executing a practical, you are expected to:
•	Execute the complete program successfully in Google Colab or the prescribed environment.
•	Display the dataset shape, sample records/images, and class distribution wherever applicable.
•	Perform appropriate preprocessing before feeding the data into the model.
•	Build, compile, and train the model.
•	Display training and validation accuracy/loss wherever applicable.
•	Generate the required predictions and evaluation results.
•	Display appropriate graphs, confusion matrices, generated images, object detection results, or Grad-CAM visualizations, depending on the problem.
•	Explain the important code sections and interpret the final output.
Merely executing the code is not sufficient. You should be able to explain what the code does, why a particular model is selected, and what the obtained output indicates.
4. Library and Environment Setup
Prepare your Google Colab environment in advance.
Install and understand the purpose of the required libraries, including:
•	TensorFlow and Keras
•	NumPy
•	Pandas
•	Matplotlib and Seaborn
•	Scikit-learn
•	OpenCV
•	Ultralytics (for YOLO-based object detection)
Use the appropriate installation commands wherever required. For example:
!pip install tensorflow scikit-learn pandas numpy matplotlib seaborn
!pip install opencv-python ultralytics
Import the required libraries before executing the program. Avoid installing unnecessary libraries for every practical.
5. CPU/GPU Recommendations
•	Google Colab CPU is sufficient for basic experiments involving Iris, Cancer, Heart Disease, and small tabular datasets.
•	GPU is recommended for CNN-based image classification, GAN, LSTM/GRU comparisons, and YOLO-based object detection.
•	For larger image datasets, use a GPU runtime whenever available.
•	Check the available hardware using:
import tensorflow as tf

print("TensorFlow Version:", tf.__version__)
print("GPU Available:", tf.config.list_physical_devices('GPU'))
Note: GPU availability depends on Google Colab resource allocation. Your programs should be written so that they can also execute on CPU, although execution may take longer.
6. Important Preparation Guidelines
1.	Practise all 15 problem statements, including dataset loading, preprocessing, model implementation, and output generation.
2.	Understand the difference between ANN, CNN, RNN, LSTM, GRU, GAN, and object detection models.
3.	Be familiar with the purpose of activation functions, optimizers, loss functions, epochs, batch size, and learning rate.
4.	Understand why a particular dataset and model are selected for a given problem.
5.	Practise troubleshooting common errors related to library installation, dataset paths, input dimensions, and GPU availability.
6.	Keep your Google Colab notebooks organised and ensure that the programs execute correctly.
7. Examination Expectations
During the examination, you may be asked to implement a given problem statement, modify an existing program, select an appropriate dataset, or explain the output and working of a particular Deep Learning model.
Questions may also test your understanding of the practical application, advantages, limitations, and real-world use of the implemented models.
Come prepared with practical implementation knowledge, conceptual clarity, and the ability to explain your code and results.

