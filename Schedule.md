## Project Schedule

**Two Big Key Milestones**  
- Create software version of our detection algorithm in MATLAB
- Translate our software solution into a hardware in Vivado HLS, this will be in real-time.

### Weekly Milestones
**Week 4:**  
_Familiarize ourselves with the following list of research papers on acoustic detections:_  
- Recognizing transient low-frequency whale sounds by spectrogram correlation
- A method for detecting whistles, moans, and other frequency contour sounds
- Detection, Classification, and Localization of Cetaceans by groups at the Scripps Institution of Oceanography and San Diego State University (2003-2013)
- Automated extraction of odontocete whistle contours
- Classification of Risso’s and Pacific white-sided dolphins using spectral properties of echolocation clicks
- Matched-field processing, geoacoustic inversion, and source signature recovery of blue whale vocalizations  
Write a report on Google Docs documentating on what we found useful and which approach we can incorporate to our project.

**Week 5:**  
- Finish detection algorithm using DFT and averages. 
- Run the algorithm on testing data. 
- Compare and calculate the error rate with the expected results. 
- Record results to Google Docs and Google Sheets. 

**Week 6:**  
Finish detection algorithm using Teager-Kaiser energy operator analysis. Run the algorithm on testing data. Compare and calculate the error rate with the expected results. Record results to Google Docs and Google Sheets.

**Week 7:**  
Finish detection algorithm using DFT and averages. Record results to Google Docs and Google Sheets.

**Week 8:**  
Finish detection algorithm using Teager-Kaiser energy operator analysis. Record results to Google Docs and Google Sheets.

**Week 9:**  
Finish presentation slides and video.

**Week 10:**  
Presentation rehearsals. 

## Stretch Goals (Less Important Milestones)
- Put our hardware solution onto a FPGA board.
- Using another template-matching method (spectrogram correlation - Mellinger and Clark, 2000) to deal with sound detection. We first use matlab to transform wave file to spectrogram image. Then using edge detection (Gillespie, 2004) to find frequency contours. Finally, we will using classification techniques to determine whether the frequency contour sound is of the desired type. 
