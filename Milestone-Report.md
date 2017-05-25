**Week 1 - 3 Milestones**:

We organized our project and divided our team into two groups. _Our group is working on detection of the fish calls_ while Jeremy's group is working on CNN classification of the fish calls. We met with Anna to talk about project specifications and she handed out to us some research paper to familiarize ourselves on the topic of signal detection algorithms.
 
**Week 4 Milestone**:

Familiarize ourselves with the following list of research papers on acoustic detections.
* Recognizing transient low-frequency whale sounds by spectrogram correlation
* A method for detecting whistles, moans, and other frequency contour sounds
* Detection, Classification, and Localization of Cetaceans by groups at the Scripps - Institution of Oceanography and San Diego State University (2003-2013)
* Automated extraction of odontocete whistle contours
* Classification of Risso’s and Pacific white-sided dolphins using spectral properties of echolocation clicks
Matched-field processing, geoacoustic inversion, and source signature recovery of blue whale vocalizations.
 
Be began to synthesize this information into code in C++, but ultimately decided to scrap this code because it was incompatible with the existing codebase.
 
**Week 5 Milestone**:

We _combined_ our week 5-6’s milestones, which were focused on software implementation, but did not do a completed report comparing the error rate between the expected output versus the actual output. We _manually_ compared the actual output of our program to verify that it works correctly.
 

Below is analysis using peaks to compute the running threshold, which was then post-processed by filtering out the noise from the expected signals.

(image url from github goes here)

The next image shows a comparison between energy based detection and threshold based detection. The top graph is the energy based filtering and the bottom graph is the threshold based filtering

(image url from github goes here)

With the two preliminary output of the signal detection algorithm, we decided to forego implementation of the energy based algorithm in hardware.  This is because, between the two algorithms, the energy based is much more complex with only a little more accurate than the thresholding algorithm.

**Week 6 Milestone**:

(image url from github goes here)

We started our hardware implementation of our signal detection algorithm. The above is a block diagram of our design, and the following table shows the hardware implementation specifications.
 
| | BRAM_18K | DSP48E | FF | LUT | Timing (ns) | Latency |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Peak Module | 0 | 0 | 284 | 774 | 4.10 | 120014 |
| Thresholding Module | 0 | 5 | 2128 | 2025 | 4.35 | 1080044 |
| Filter Module | 0 | 0 | 186 | 367 | 4.10 | 120007 |
| Audio Parse Module | 64 | 0 | 369 | 323 | 3.94 | 5003 |
| Available | 280   | 220 | 106400 | 53200 | - | - |
| Total | 64 | 5 | 2967 | 3489 | - | 1325068 |
| Utilizations (%) | ~4 | ~44 | ~36 | ~15 | - | - |
| Max | - | - | - | - | 4.35 | - |
 
 
**Final Sprint**:
 
| Week | Task | Assigned to |
| :-- | :-- | --- |
| Week 7 | Interface with Zedboard | Ryan, Jack |
| Week 8 | Fine tune accuracy, compare expected results with actual results | Jiashen, Jack |
| Week 9 | Write report, create final presentation slides, make video | All members |
| Week 10 | Presentation | All members |
 
