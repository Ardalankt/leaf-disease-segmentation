# Leaf Disease Segmentation using Mask R-CNN

This project detects diseased areas on plant leaves using Mask R-CNN (ResNet50-FPN). The model predicts pixel-wise masks, so you can see exactly which parts of the leaf are affected.

The project was developed collaboratively (Ardalan and Amin) and trained locally on an NVIDIA RTX 3070 Ti Laptop GPU (Amin's laptop).

---

## **Project Features**

- Instance segmentation with Mask R-CNN
- Backbone: ResNet-50 + FPN
- Dataset: Kaggle Leaf Disease Segmentation Dataset
- Dataset split: 70% Train / 15% Validation / 15% Test
- Data augmentation: random horizontal flips
- Validation loss monitoring to avoid overfitting
- Early stopping with automatic saving of the best model
- Prediction visualization (masks + confidence scores)

---

## **Dataset**

We used the dataset listed below:

**Leaf Disease Segmentation Dataset**
[https://www.kaggle.com/datasets/fakhrealam9537/leaf-disease-segmentation-dataset](https://www.kaggle.com/datasets/fakhrealam9537/leaf-disease-segmentation-dataset)

Each sample contains:

- A high-resolution leaf image
- A binary mask showing diseased regions

The dataset is manually labeled and good for training segmentation models.

---

## **Model Architecture**

- **Backbone:** ResNet-50
- **Layers:**

  - Layer1: 256
  - Layer2: 512
  - Layer3: 1024
  - Layer4: 2048

- **FPN:** multi-scale features (P2–P6)
- **RPN:** proposes candidate boxes
- **ROI Align:** extracts features per region
- **Heads:** classification + box regression + mask prediction (28×28)

---

## **Results**

After 10 training epochs, the model achieved:

| Metric    | Score  |
| --------- | ------ |
| Mean IoU  | 0.6081 |
| Mean Dice | 0.7231 |
| Mean AUC  | 0.9443 |

**Notes:**

- Dice 0.72 → good overlap with real masks
- IoU 0.61 → moderate segmentation accuracy
- AUC 0.94 → model is confident in separating diseased vs healthy areas
- Early stopping helped avoid overfitting
- Augmentation improved generalization
- Predictions capture irregular lesion shapes well

---

## **Future Work**

In the future, we plan to explore more advanced segmentation architectures that are known to perform better than Mask R-CNN on small and irregular lesion patterns. In particular, we want to experiment with U-Net variants (U-Net++, Attention U-Net) and DeepLabv3+, which typically achieve higher IoU and Dice scores on leaf disease datasets. We also aim to try transformer-based models such as SegFormer or Mask2Former, as these represent the current state-of-the-art in semantic and instance segmentation.
