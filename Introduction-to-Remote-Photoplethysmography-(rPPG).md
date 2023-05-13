Welcome to the "Introduction to Remote Photoplethysmography(rPPG)".

In this section, you will learning what rPPG is, and then understand about how it works!

Before starting this section, let's star the rPPG GitHub and join the community to grow our open source project together.

# What is PPG [1]?

How can we observe blood flow? Just as throwing a stone into a lake creates ripples, subtle changes occur along the blood vessels when the heart beats to pump blood. This is called a plethysmogram (PTG). The speed at which pulse waves move is much faster than the speed at which blood flows. It takes about 1 to 2 seconds for blood from the heart to reach the fingertips, but it is said that pulse waves take about 0.16 seconds.

PPG measures these pulse waves. This is because the speed at which pulse waves move is affected by blood vessel conditions such as arterial thickness and blood density, so it becomes data to know the condition of a person's circulatory system-heart and blood vessels. Since you can know your heart rate by continuously measuring it, you can guess your overall heart health or physical fitness level just by measuring your pulse wave well.

So how do we measure pulse waves with light? Investigate and understand the fine blood flow that changes according to the pulse wave. When light is projected from the PPG sensor to the skin, the amount of light absorbed varies according to the amount of blood flow. Therefore, by measuring how much light is absorbed, the change in blood volume can be known.

<img src="https://news.samsungdisplay.com/wp-content/uploads/2021/12/1221_4.gif"  width="50%" height="50%">[PPG Measurement]

PPG is a non-invasive method of obtaining pulse waveforms in blood vessels by using optical characteristics of changes in blood vessels in the skin, and is used to determine the state of heartbeat. According to Beer–Lambert's law, the absorbance of a single compound is proportional to its concentration. Hemoglobin has the highest absorbance at the green wavelength, which is a wavelength of 532 nm, in the visible ray band, and its absorbance is high at a wavelength of 980 nm, including the IR band. Use The rPPG measurement method using an RGB camera focuses on the fact that the ROI value extracted from each frame is similar to the PPG waveform.

<img src="https://www.mdpi.com/sensors/sensors-21-07923/article_deploy/html/images/sensors-21-07923-g001-550.jpg"  width="50%" height="50%">[Hemoglobin Light absorption]

# what is rPPG?
If PPG measures the optical change of the fingertip to extract BVP (Blood volume pulse), rPPG is a method to extract BVP from the face.
The pixels extracted from a face image taken with the RGB camera have face reproduction information, noise, and BVP values. Various methods for extracting the BVP have been studied by analyzing the raw signal in which various information is combined.

## ROI(Region of Interest) in rPPG [2]

rPPG measures BVP as the difference between the amount of light absorbed into the skin and the amount of reflected light. Therefore, the greater the difference between the amount of absorption and the amount of reflection, the more accurate the measurement result.
The extent to which hemoglobin absorbs light is affected by the thickness of the skin[3].

<img src="https://www.mdpi.com/sensors/sensors-21-03745/article_deploy/html/images/sensors-21-03745-g013-550.jpg"  width="30%" height="30%">[Light absorption induced by the blood vessel with different depths.]

In rPPG, the measurement source is the face, and the face has different thicknesses depending on the area.

<img src="https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/asj/35/8/10.1093_asj_sjv079/1/m_sjv07901.jpeg?Expires=1686260661&Signature=gp4ZO3eeSBGPX1wj559lYS3vvNCPeCdRDmk-EknpTto1j2I4lstTRrZ4gZgjXnFAYNvRWovTT4avk0V5PcvpNEjwkblrrrHFs3PT9tVCi55yLI2D5yZqYqQQN4-6Ae2eaepeVO8tuh3twp2ym879I8pBMftikkay2xiyTQA1-dQv7ezYgJgTzkB3sKUJMzi2uKWf7cbUhlyrVnRp5ofvUA3w9SXgw5yoy0NBIM9r2SHpsH3TZYTeOOhYSNcKq8b56t-JtnLtD-uteuB5IigjE-S~OQ-mlcC~UevyN4Vnyn~igf5PwcjrO9P-w-Ba5HlCeHn6aEPQH~R2pOpfybmGCg__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA"  width="25%" height="25%">[Skin Thickness]

Segment the face area as follows, and proceed with evaluation with unsupervised methods

<img src="https://www.mdpi.com/sensors/sensors-21-07923/article_deploy/html/images/sensors-21-07923-g005-550.jpg"  width="50%" height="50%">[Face Segment]

When the segmented face regions were evaluated, it was confirmed that the areas marked in yellow had the best performance, and the areas in blue had poor performance. Thus, it can be seen that the rPPG result depends on the thickness of the skin.

<img src="https://www.mdpi.com/sensors/sensors-21-07923/article_deploy/html/images/sensors-21-07923-g011-550.jpg"  width="50%" height="50%">[exp result]







### reference

[1][LED로 심박수를 측정한다고? '광혈류측정 센서(PPG)'](https://news.samsungdisplay.com/30140)

[2][Kim, D.-Y.; Lee, K.; Sohn, C.-B. Assessment of ROI Selection for Facial Video-Based rPPG. Sensors 2021, 21, 7923. https://doi.org/10.3390/s21237923 ](https://www.mdpi.com/1424-8220/21/23/7923)

[3][Chen B, Zhang Y, Gao S, Li D. Extraction of the Structural Properties of Skin Tissue via Diffuse Reflectance Spectroscopy: An Inverse Methodology. Sensors. 2021; 21(11):3745. https://doi.org/10.3390/s21113745](https://www.mdpi.com/1424-8220/21/11/3745)

[4][Chopra, K.; Calva, D.; Sosin, M.; Tadisina, K.K.; Banda, A.; De La Cruz, C.; Chaudhry, M.R.; Legesse, T.; Drachenberg, C.B.; Manson, P.N.; et al. A comprehensive examination of topographic thickness of skin in the human face. Aesthetic Surg. J. 2015, 35, 1007–1013.](https://academic.oup.com/asj/article/35/8/1007/249004)