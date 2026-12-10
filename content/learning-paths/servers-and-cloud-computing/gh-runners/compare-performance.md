---
title: Compare the performance of PyTorch backends
weight: 5

### FIXED, DO NOT MODIFY
layout: learningpathall
---

## Compare inference with oneDNN enabled and disabled

The **Test Model** workflow uses one checkpoint and one PyTorch image for both measurements. The test script uses the same batch of images and thread count, then changes the `torch.backends.mkldnn.enabled` setting. In PyTorch, the `mkldnn` name identifies the [oneDNN backend](https://docs.pytorch.org/docs/stable/notes/mkldnn.html).

Open the **Run testing script** log or the `inference-report` artifact from your test run. Compare the two sections labeled `oneDNN disabled` and `oneDNN enabled`.

- Read **Median batch inference time** in each section to compare timing. The benchmark warms up inference and measures repeated calls outside the profiler.
- Inspect the profiler tables to see which convolution operators PyTorch used. An `aten::mkldnn_convolution` row shows that the convolution was dispatched through oneDNN. The operator used when oneDNN is disabled depends on the build and runner.
- Review the accuracy line for the complete GTSRB test split. The timing and profiler tables use one batch.

Compare timings from the same run. Rerun the test with the same training artifact to see how much the measurements vary on hosted runners. Use the measured values to determine whether enabling oneDNN helped this model on that run.

Continue to package and serve the trained model.
