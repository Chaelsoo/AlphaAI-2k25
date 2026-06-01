# Find the Water

> Segment water bodies from satellite imagery.

[Kaggle competition](https://www.kaggle.com/competitions/find-the-water)

## What's the problem?

Given a satellite image, produce a segmentation mask that identifies which pixels are water. Unlike image classification where you output one label per image, segmentation outputs a prediction for every single pixel.

The masks use 0 for "not water" and 1 for "water". The model needs to learn where rivers, lakes, and ponds are, purely from the visual patterns in the satellite image.

## Two approaches (two notebooks)

This was the challenge I spent the most time on, so I ended up with two separate attempts.

### Approach 1: Start from scratch (Find_The_Water.ipynb)

First step was just understanding the data: load images and masks, visualize which pixel values actually appear in the masks, and overlay them on the original images to see what the model is supposed to learn.

```python
# mark water pixels in blue over the original image
overlay[mask_c == 1] = [0, 0, 255]
```

From there, the goal was to build a segmentation pipeline directly on the training data without relying on anything pretrained.

### Approach 2: Load pretrained water-body weights (atlantis.ipynb)

Instead of training from scratch, I tried to load weights from a model already trained specifically on water body segmentation. The architecture is a DeepLab-style network:

**Backbone: ResNet with dilated convolutions**
Normal convolutions lose spatial resolution as you go deeper (because of pooling). Dilated convolutions solve this by introducing gaps between kernel elements, which increases the receptive field without losing resolution. This matters a lot for segmentation since you need fine-grained spatial output.

**PSPModule (Pyramid Pooling Module)**
Pools features at multiple scales (1x1, 2x2, 3x3, 6x6) and concatenates them. This lets the model see both local detail and global context at the same time, which helps when you need to decide "is this water?" based on surrounding context.

```
Input -> ResNet (dilated) -> PSPModule -> segmentation mask
```

The challenge was getting the pretrained weights to actually load without shape or naming mismatches. That took most of the time.

### Why two notebooks?

The direct approach taught me the dataset. The pretrained approach was a bet that a domain-specific model would just work out of the box. It didn't exactly, but I learned more from debugging it than I would have from a clean run.

## Stack

`torch` `PIL` `numpy` `matplotlib`
