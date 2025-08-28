# ResNet18 CIFAR-10 Classification

This notebook implements a ResNet-18 architecture for image classification on the CIFAR-10 dataset using TensorFlow and Keras.

## Features

- Loads and preprocesses CIFAR-10 data
- Data augmentation (random shifts, flips, rotation, zoom)
- Custom ResNet-18 model with residual blocks and dropout
- Model training with validation split and checkpointing
- Evaluation on test data
- Visualization of training loss and accuracy
- Confusion matrix and classification report

## Usage

1. **Install dependencies**  
   Make sure you have TensorFlow, scikit-learn, matplotlib, seaborn, and numpy installed.

   ```sh
   pip install tensorflow scikit-learn matplotlib seaborn numpy
   ```

2. **Run the notebook**  
   Open `ResNet18_(cifar_10).ipynb` in Jupyter Notebook or VS Code and run all cells.

## Main Steps

- **Data Loading:**  
  Loads CIFAR-10 and splits into training, validation, and test sets.

- **Data Augmentation:**  
  Uses `ImageDataGenerator` for real-time augmentation.

- **Model Definition:**  
  Implements ResNet-18 with custom residual blocks.

- **Training:**  
  Trains the model for 10 epochs, saving the best weights.

- **Evaluation:**  
  Loads best weights, evaluates on test set, and prints accuracy.

- **Visualization:**  
  Plots training loss and accuracy curves.

- **Analysis:**  
  Computes and plots confusion matrix, prints classification report.

## Output

- **Accuracy on training and test sets**
- **Loss and accuracy plots**
- **Confusion matrix heatmap**
- **Classification report (precision, recall, f1-score)**

## File Structure

- [`ResNet18_(cifar_10).ipynb`](ResNet18_(cifar_10).ipynb): Main notebook

## References

- [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html)
- [ResNet Paper](https://arxiv.org/abs/1512.03385)

👨‍💻 Author Muhammad Muaaz