# Indo Fashion Classification

Multi-model clothing category classification on the Indo Fashion Dataset.

Three pretrained models were compared for 15-way garment classification, including categories such as saree, lehenga, kurta, sherwanis, and mojaris.

## Dataset

- 15 balanced classes
- 400 training images per class and 100 validation images per class
- Total: 6,000 training images and 1,500 validation images
- All images were resized to 224 x 224
- Training augmentation: random horizontal flip, small rotation, and color jitter

## Approach

The notebook compares three transfer learning setups:

**EfficientNet-B0**
- Backbone frozen
- Only the classification head was trained
- Smallest number of trainable parameters

**ResNet-50**
- Most layers frozen, but the last residual block was unfrozen
- Classification head trained on top
- More flexible than EfficientNet while still using pretrained features

**CLIP ViT-B/32**
- Fine-tuned with contrastive image-text training
- Only the projection layers were trained
- Evaluated by matching image embeddings with class text embeddings

Early stopping with patience 5 was used for all models, based on validation loss.

## Training Summary

- EfficientNet was trained for 30 epochs
- ResNet-50 stopped early at epoch 8
- CLIP stopped early at epoch 10

The learning curves show very different behavior:

- **EfficientNet** kept improving steadily, but slowly. Training and validation losses both decreased throughout training, which suggests the model was still learning and was not strongly overfitting. However, because the backbone was fully frozen, its capacity to adapt to the dataset was limited.
- **ResNet-50** learned the fastest and reached the best validation performance. Its validation loss improved quickly in the first few epochs and then started to rise slightly while training loss kept falling. This is a clear sign that overfitting began after the early epochs, which is why early stopping was important.
- **CLIP** achieved strong accuracy, but its contrastive validation loss stayed almost flat after the first few epochs. This suggests that fine-tuning helped, but the model was less directly optimized for the final classification task than ResNet-50.

## Evaluation Results

| Model | Validation Accuracy | Macro F1 | Best Validation Loss |
|---|---:|---:|---:|
| EfficientNet-B0 | 0.7407 | 0.7371 | 0.8539 |
| ResNet-50 | **0.8347** | **0.8332** | **0.5506** |
| CLIP ViT-B/32 | 0.8213 | 0.8202 | 3.5494 |

## Best Model

**ResNet-50 is the best model for this task.**

It achieved the highest validation accuracy and macro F1 score, and it reached that performance quickly with only 8 epochs of training. The validation loss was also the lowest among the three models. This points to a good balance between feature reuse and task adaptation: the frozen early layers kept strong generic visual features, while the unfrozen last block allowed the model to adapt to Indo-fashion-specific details.

## Why the Models Behaved Differently

**ResNet-50 performed best because it had the right amount of flexibility.**  
The model was able to adapt to the dataset without needing to relearn all features from scratch. That helped it capture garment shape, texture, and region-specific clothing patterns better than the fully frozen EfficientNet setup.

**CLIP performed strongly because its pretraining already gives it semantic understanding of clothing-related concepts.**  
Even though it was not trained as a standard classifier, it still generalized well. The slightly lower score compared with ResNet-50 is reasonable because the task was evaluated through contrastive embedding matching rather than a direct classification head.

**EfficientNet-B0 was the weakest of the three because it was too constrained.**  
With the backbone frozen, the model had limited ability to adapt to this specialized fashion dataset. The training curve also suggests it had not fully converged by epoch 30, so it likely needed either more epochs or some unfrozen layers to improve further.

## Class-Level Observations

Some classes were easier across models, especially categories with distinctive shapes or styles such as **nehru_jackets, sherwanis, blouse,** and **palazzos**.

Harder classes included **dhoti_pants, gowns,** and **women_kurta**, which were more likely to be confused with visually similar garments. These categories have overlapping silhouettes or textures, so they are naturally more difficult to separate.

## Recommendation

For this notebook, the best final choice is **ResNet-50**. It gives the best overall accuracy, the best macro F1, and the cleanest validation behavior. CLIP is a strong second choice if semantic image-text matching is useful, while EfficientNet-B0 works as a lighter baseline but does not match the other two models on this dataset. Also the training data we used was very less (400) which caused overfitting which can be improved by using more data

