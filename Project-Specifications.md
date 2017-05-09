## Project Specifications

### Project Overview
Our society is hugely depended the ocean’s ecosystem, but for the past few decades we have observed a decline in marine biodiversity. Chief among reasons that this project exists is to inform the public about the long-term trends in marine life, in order to inform public opinion.  To help study the long term trends of marine life, our project is to record and classify fish acoustics in the Gulf of Mexico. This project has two parts, the first part is to build an acoustic signal detection algorithm to filter out the background noise from the actual fish calls with the use of high-pass filter, discrete Fourier transformation, and Teager-Kaiser energy operator. The second part is to further filter out the false positive calls as well as labeling the species of the fish with convolutional neural network. This project will provide a framework to detect and classify fish acoustics for researchers to predict the trends marine lives. 

Our team is focused on the first phase of this project.

## Project Approach
We will apply discrete Fourier transformation to out acoustic data, then we will analyze the discrete Fourier transform (DFT) data by chucks, taking the average and creating a threshold. Our algorithm will then do a second pass on our data to see if at any point the threshold has been reached. If it went over the threshold, we will record the starting and ending time.

To analyze our data more accurately, we will then use the Teager-Kaiser operator to measure the energy of our sound waves, which will provide us additional data if have encountered a fish call or not.

## Team members and their roles  
Chao (Jack) Li - developer  
Jiashen Wang - developer  
Ryan Wagner - developer  

## Project Objectives, Milestones, and Major Deliverables

### Signal detection algorithm using averages in MATLAB.
- Developers: Jack, Jiashen
- Deliver date: May 7th

### Signal detection algorithm using Teager-Kaiser energy operator in MATLAB
- Developers: Jack, Ryan
- Deliver date: May 14th

### Signal detection algorithm using averages in Vivado HLS.
- Developers: Jack, Jiashen, Ryan
- Deliver date: May 21st

### Signal detection algorithm using Teager-Kaiser energy operator in Vivado HLS
- Developers: Jack, Jiashen, Ryan
- Deliver date: May 28th

### Project slides and video promotion
- Responsible: Jack, Jiashen, Ryan
- Deliver date: June 4th

_Our specific goal of this quarter is to use 2-year manually classified data to create an algorithm which can convert wav files to time interval of signal occurrence. Our long term goal is to provide oceanology scientists an automated tool to   analyze the long-term trends in fish sound occurrence in the Gulf of Mexico and make them easier to study the human impacts such as overfishing, industrial pollution, and oil spills on that sea area._

## Constraints, Risk and Feasibility

One potential stumbling block is the hardware detection algorithm does not run in real-time due to constraints such as memory and complexity of the algorithm. Realistically, our software detection algorithm should perform as expected, while the hardware implementation might have some delay .

## Risks

### Software solution misses too many acoustic calls
- Avoidance: relax constraints, our results will be passed to another group which will use convolutional neural network for further filterings. 
### Hardware solution runs too slowly
- Avoidance: research on different architecture that enables efficient computation and change our code blocks to better fit hardware’s layout and memory access.
### Our teams produce output that is not compatible with each other.
- Avoidance: Create a standard format to send as output and expect as input for both phases.

## Feasibility

This is an ongoing project, and as such as are optimizing what already exists (improving the state of the art).  It is feasible in this respect since we are offering an improvement rather than an invention (conceptually less challenging).  On the other hand, our improvements may not be accepted.  The cost required for our project is the time cost of collaboration with TSRI, and we will not be paid.  The value to be derived is the prospect of improving the tracking of aquatic life and increased interest in the subject as a result.  This would bring in more revenue in the form of investment and grants to the Institute in the future.

## Group Management

**What are the major roles in your group’s management?**  
_Everyone have the same responsibility_
	
**How will decisions be made? By leader, consensus?**  
_By consensus_

**How will you communicate? Email, meetings in the lab, discussion board?**  
_Facebook Messenger_

**How will you know when you’re off schedule, and how will you deal with schedule slips?**  
_Weekly meetings to see our progress_

**Who is responsible for which deliverables and milestones?**  
_Responsibilities and deliverables are under Project Objectives, Milestones, and Major Deliverables and Weekly Milestones_

## Project Development

**What are the development roles and who will handle them?**  
_Everyone have equal responsibilities. Weekly meeting is required to see the progress of our sprint._

**What hardware/software will you use? What do you have available? What do you need?**  
_We will use MATLAB for our software solution and Vivado HLS for our hardware solution. Our stretch goal is to have our hardware solution running on a FPGA board. If time permits, we will need a FPGA board for testing._

**How will you do testing?**  
_We have hand annotated data from experts. Therefore we can compare our results to the expected results._

**How will you do documentation?**  
_Our documentation will be on Google Docs due to its flexibility and share-ability. We will provide specifics of our algorithms and data its data via Google Sheets._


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
