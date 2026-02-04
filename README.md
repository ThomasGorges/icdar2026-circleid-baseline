# CircleID Baseline (ICDAR 2026)

This repository contains a minimal ResNet18 baseline for the CircleID competition (writer identification + pen classification) of ICDAR 2026.
We provide a single notebook for both tasks, which finetunes a pretrained ResNet 18 and create a submission file for the respective Kaggle challenge.

## Dataset

The dataset can be downloaded from the [Pen Classification](https://www.kaggle.com/competitions/icdar-2026-circle-id-pen-classification/) & [Writer Identification](https://www.kaggle.com/competitions/icdar-2026-circle-id-writer-identification/) Kaggle Challenges.

### Data layout:
- `train.csv`: `image_id`, `image_path`, `writer_id`, `pen_id`
- `test.csv`: `image_id`, `image_path`
- The `images` folder should contain the images as PNG files.

`writer_id` is a string in the form `W01`, `W02`, ..., `W51`.

`pen_id` is an integer in the range 1 - 8.

## Writer task

Set `TASK = "writer"` in `baseline.ipynb`.

Outputs:

- `submission_writer.csv` (`image_id`, `writer_id`)
- `baseline_writer.pt`, `baseline_writer_best.pt`, `log_writer.json`

Notes:

- For unseen writers, the baseline predicts `-1` using a simple confidence threshold.

## Pen task

Set `TASK = "pen"` in `baseline.ipynb`.

Outputs:

- `submission_pen.csv` (`image_id`, `pen_id`)
- `baseline_pen.pt`, `baseline_pen_best.pt`, `log_pen.json`


## Configuration

At the top of `baseline.ipynb`:

- Folder paths
- `EPOCHS`, `BATCH_SIZE`, `LEARNING_RATE`, `IMG_SIZE`, `VAL_FRAC`
- `WRITER_UNKNOWN_THRESHOLD` (used for writer task only)

## License

See `LICENSE`.

## References

- ResNet: He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. In Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 770-778).
- ImageNet: Deng, J., Dong, W., Socher, R., Li, L. J., Li, K., & Fei-Fei, L. (2009, June). Imagenet: A large-scale hierarchical image database. In 2009 IEEE conference on computer vision and pattern recognition (pp. 248-255). Ieee.