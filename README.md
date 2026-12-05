### QTGMC
---

QTGMC (Quick Temporal Gaussian Motion Compensation) is an open source Avisynth script for performing
high quality deinterlacing of an interlaced source, or antialiasing of a progressive source.

It was originally based on TempGaussMC_beta2 by Didée, and previously modified by Vit, A.SONY and Dogway.

This mod adds the following improvements:

- Added Tuning="Animation" option to prevent character outline artefacts on 2d animation content
- Adjusted ThSCD1 default to prevent full frame bob shimmer on scenefades when InputType=2/3 
- Prevent discarding every alternate frame's properties when InputType=2/3

To find the changes, search QTGMC.avsi for "v3.385s begin".

#### Demos
   
```
source = "demo1.mp4"  # https://drive.google.com/uc?export=download&id=1BICx2n3fU9809uWoRlAPCyT8GgKS3ajP

LWLibavVideoSource(source, cache=false)

StackHorizontal(
\ QTGMC(InputType=1, Preset="slow").SubTitle("Tuning=undefined", align=5).Prefetch(4),
\ QTGMC(InputType=1, Preset="slow", Tuning="Animation").SubTitle("Tuning=Animation", align=5).Prefetch(4)
\ )

```
<img width="656" height="240" alt="demo1" src="https://github.com/user-attachments/assets/dec3cd55-f529-4dde-b68e-e19c2efaa5f8" />
</br></br>

   
```
source = "demo2b.mkv" # https://drive.google.com/uc?export=download&id=1jtYgJncxCjxXn_8_FVwAcgZmy3-ksuMh

LWLibavVideoSource(source, cache=false)

StackHorizontal(
\ QTGMC(InputType=2, Preset="slow", ThSCD1=180).SubTitle("ThSCD1=180 (previous default)", align=5).Prefetch(4),
\ QTGMC(InputType=2, Preset="slow", ThSCD1=undefined).SubTitle("ThSCD1=400 (new default)", align=5).Prefetch(4)
\ )
```
<img width="640" height="240" alt="demo2b" src="https://github.com/user-attachments/assets/05f7749f-cb93-41e5-a410-e7d2074c68f9" />
</br></br>
