Facial Expression Classification Project
This project contains a deep learning model designed to classify human facial expressions from image data. The initial baseline model, built on a ResNet-18 architecture, was systematically upgraded to improve accuracy and generalization.

Key improvements include adopting a more advanced EfficientNet-B0 architecture, implementing a richer set of data augmentation techniques, and integrating sophisticated training strategies like MixUp and Label Smoothing. These changes are encapsulated in the upgraded_training.py script.

Project Objective
The primary goal of this project is to develop a robust classification model that can accurately identify human facial expressions from a dataset of grayscale images. The model is trained to assign one of three distinct emotional categories based on pixel data.

Model Enhancement Strategy
The initial implementation provided a solid baseline. To build upon it, a series of strategic upgrades were implemented to create a more powerful and resilient model.


1. Architecture Upgrade: From ResNet-18 to EfficientNet-B0
  The model architecture was transitioned from ResNet-18 to EfficientNet-B0.

  Rationale: EfficientNet models offer a state-of-the-art balance between computational efficiency and accuracy. They are designed using a compound scaling method that uniformly scales network depth, width, and resolution, allowing them to capture more complex and subtle features in the image data without a prohibitive increase in computational cost.


2. Advanced Data Augmentation
  To improve the model's ability to generalize, the set of data augmentations was significantly expanded.

  New Techniques Implemented:

    ColorJitter: Randomly alters the brightness, contrast, and saturation of images, making the model less sensitive to lighting conditions.

    RandomAffine: Applies shear and translation transformations, helping the model recognize expressions from different angles and positions.

    RandomErasing: Randomly occludes rectangular regions of an image, forcing the model to learn from incomplete data and focus on a wider array of facial features rather than over-relying on one area.


3. Enhanced Training & Regularization Techniques
  Two key techniques were enabled to improve training dynamics and prevent overfitting.

  Label Smoothing (LABEL_SMOOTH = 0.1): This technique adjusts the target labels (e.g., from [0, 1, 0] to [0.05, 0.9, 0.05]). It discourages the model from becoming overconfident in its predictions, leading to better calibration and generalization.

  MixUp (MIXUP_ALPHA = 0.2): This method creates new training examples by taking linear combinations of existing images and their labels. It encourages the model to learn simpler, smoother decision boundaries between classes, which enhances its robustness.


4. Hyperparameter Optimization
  Key training parameters were adjusted to complement the new architecture and techniques:

  Epochs: Increased from 10 to 20 to allow the more complex model sufficient time to converge.

  Weight Decay: Increased to 1e-2 to apply stronger regularization, which is necessary for larger models to prevent overfitting.

  Image Size: Increased to 224x224 to match the optimal input resolution for the EfficientNet architecture.

  Evaluation and Expected Outcomes
  The model's performance is continuously evaluated on a held-out validation set during training. The primary metric for success is validation accuracy. The model weights that achieve the highest validation accuracy are saved for inference.

  A Confusion Matrix is used for a more detailed performance analysis. It visualizes the model's predictions, showing which classes are frequently confused with others. For example, the matrix below shows the performance of a trained model on the validation set.

  Based on the implemented upgrades, we anticipate the following outcomes:

  Higher Validation Accuracy: A final validation accuracy surpassing the initial 84% baseline.

  Improved Generalization: A smaller gap between training accuracy and validation accuracy, indicating less overfitting.

  Increased Robustness: Better performance on the final test set due to the comprehensive data augmentation and regularization.


Conclusion and Future Work
  The upgraded_training.py script represents a significant advancement over the baseline model. By leveraging a more powerful architecture, advanced augmentation, and modern training techniques, the model is well-positioned to achieve a higher level of accuracy and reliability.

  The most logical next step to further enhance performance would be to implement full K-Fold Cross-Validation. The current script only utilizes a single split of the data. By training models on all 5 folds and ensembling their predictions, we can produce a more robust final submission that is less susceptible to the statistical anomalies of a single data split.
