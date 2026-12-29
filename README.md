# License plate detection

**Archived computer vision study** · Image collection, TensorFlow object detection and model export.

![Number plate detection project cover](Assets/logo.jpg)

## Read the experiment

| Step | Notebook | What to inspect |
| --- | --- | --- |
| 01 | [Collect and label images](1.%20Image%20Collection.ipynb) | Folder setup, capture, labels and train/test partitioning |
| 02 | [Train and evaluate](Plate%20Number%20Detection.ipynb) | TFRecords, model configuration, checkpoint loading and evaluation |
| 03 | [Review inference and export](Plate%20Number%20Detection.ipynb) | Single-image and webcam examples, frozen graph, TFJS and TFLite |

## Reproduction notes

This is a historical notebook snapshot. Start with a disposable Python environment and review the notebook setup cells and [error guide](Error%20Guide.md) before running anything. The repository does not bundle a training dataset, a pinned environment or a trained checkpoint. Use images you have permission to process and keep identifying details out of published examples.

The notebooks follow [Nicholas Renotte’s TensorFlow Object Detection course](https://github.com/nicknochnack/TFODCourse). The local links above point to this project’s notebooks.

## What would establish accuracy?

Use a held-out set with separate vehicles across splits. Record the number of images, lighting conditions, detection precision, recall and mean average precision. Report exact text matches separately if evaluating OCR. The cover is illustrative. This archive makes no measured accuracy claim.

## License

The original README identifies the project as MIT licensed. This snapshot does not include a standalone license file. Check the terms for third-party dependencies and course material separately.

---

[**Explore MohBuilds**](https://github.com/MohBuilds) · [Muhammad Yekini](https://myekini.vercel.app/)
