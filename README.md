# OceanScope

Where does a reconstructed wave crest sit above or below the simulated surface? OceanScope lets you compare the two surfaces at the same frame, select a region and inspect the height error along a cross section.

[Open the interactive demo](https://alsc001.github.io/oceanscope-workbench/?lang=en) · [Compare your own VDB files](https://alsc001.github.io/oceanscope-workbench/?lang=en#workspace-experiments) · [Research background](https://alsc001.github.io/projects/ocean-reconstruction.html?lang=en) · [中文入口](https://alsc001.github.io/oceanscope-workbench/?lang=zh)

[![OceanScope height maps and surface profiles](https://alsc001.github.io/oceanscope-guide/ui-en-height.webp)](https://alsc001.github.io/oceanscope-workbench/?lang=en#analysis-height)

## Try the sample

1. Open frame **1049** in [3D spatial](https://alsc001.github.io/oceanscope-workbench/?lang=en#analysis-spatial) and rotate the reference and reconstructed surfaces to compare their crests.
2. In [Height & ROI](https://alsc001.github.io/oceanscope-workbench/?lang=en#analysis-height), choose a point on a crest. The signed difference is the reconstructed height minus the reference height. A positive value means the reconstruction is higher there.
3. Inspect the velocity field in **Field slices**. Export a figure or a table from **Reports & restore**.

The sample pairs Best_1027 with Gentle GT. Surface and height data cover 96 frames (1001–1096). Full volume and velocity slices are available for frames 1001, 1049 and 1096. For your own experiments, select reference and predicted VDB files with matching frame numbers. Processing runs in your browser.

## Versions

| Version | What you can explore |
| --- | --- |
| [2.0 · Demo 51](https://github.com/ALSc001/oceanscope-workbench/releases/tag/v2.0.0-demo.51) | Interactive field analysis, regional error measurements and local VDB comparisons. |
| [1.1.0 · Original workbench](https://github.com/ALSc001/oceanscope-workbench/releases/tag/v1.1.0) | The original viewer, saved field comparisons and three wave conditions. The release includes the public client and build instructions. |

## Review and contribute

[Review frames 1050 and 1054](https://alsc001.github.io/oceanscope-workbench/?review=b-pair&metric=rmse&lang=en#analysis-height) · [Metric code](review/b-case-metrics.js) · [Contribution guide](review/CONTRIBUTING.md) · [Discussion](https://github.com/ALSc001/oceanscope-workbench/issues/1)

This repository distributes the browser demo, sample data and reviewable metrics. The application source is maintained separately. See the [data provenance](public-source-summary.md), [file checksums](release-manifest.json), [third-party notices](THIRD_PARTY_NOTICES.md) and [deployment notes](DEPLOYMENT.md).

## 中文使用说明

从[第 1049 帧](https://alsc001.github.io/oceanscope-workbench/?lang=zh)开始，在「高度与 ROI」里选取波峰，查看重建水面与参考水面的高度差。进入「场切片」可检查速度场，再从「报告与恢复」导出图表和数据。

在[我的实验](https://alsc001.github.io/oceanscope-workbench/?lang=zh#workspace-experiments)中分别选择参考与预测 VDB，文件按末尾帧号配对，计算在浏览器内完成。可在示例工作区切换到「批注」，将意见保存在本机或提交到 [GitHub 公开讨论](https://github.com/ALSc001/oceanscope-workbench/issues)。如需修改 B 区域指标，请参阅[贡献指南](review/CONTRIBUTING.md)。
