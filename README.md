# Golf Impact Detection through Ball-Neighborhood Verification and Motion-Cue Fusion

This repository contains **v4**, a later implementation with a revised rule for estimating the impact frame. The detector uses Gaussian voting to locate the ball in a side-view video. It combines optical flow with image changes near the ball, verifies the candidate impact, and refines the impact timing using the motion-mask endpoint.

![Golf impact detection from a side-view video, showing preprocessing, ball detection, and impact timing](grapicabstract.png)
