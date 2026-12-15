## Background

Indonesian peatlands play an important role in regulating the global carbon cycle and supporting diverse ecosystems. However, their organic-rich soils make them highly vulnerable to prolonged fires, particularly during periods of dry weather. Peatland fires can release substantial amounts of stored carbon, degrade ecosystems, and contribute to severe air pollution, creating environmental and public health challenges across the region.

Anticipating fire activity before it occurs is therefore important for improving preparedness and supporting early warning systems. Subseasonal forecasting, which focuses on predicting conditions several weeks ahead, offers an opportunity to extend the lead time available for fire management and response. However, predicting fire activity at these timescales remains challenging because it depends on interactions between atmospheric conditions, land-surface processes, and vegetation characteristics.

This study explores the use of deep learning to investigate subseasonal wildfire prediction in Indonesian peatlands. Using a U-Net architecture and climate-related predictors, we examine whether spatial patterns in environmental conditions can help anticipate variations in fire activity.

The fire target was transformed using:

```{math}

with:

````markdown
```{math}
:label: eq-log-transform

y' = \log\left(1 + \frac{y}{0.01}\right)

y' = \log\left(1 + \frac{y}{0.01}\right)
```
