# Flowchart
> [!NOTE]
> The first sample is always sent, no matter it's day or night or battery level is too low.

> [!NOTE]
> Each sampling loop takes around 170-180 seconds. It consists of 5 smaller loops, where 20 samples of the light sensor are taken with both maximum and minimum gain. This approach enhances the accuracy of the standard deviation.

![darksky_flow_diagram.svg](../assets/darksky_flow_diagram.svg)
