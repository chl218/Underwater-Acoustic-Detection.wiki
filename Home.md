# Underwater Acoustic Detection


## Project Overview
Our society is hugely depended the ocean’s ecosystem, but for the past few decades we have observed a decline in marine biodiversity. Chief among reasons that this project exists is to inform the public about the long-term trends in marine life, in order to inform public opinion.  To help study the long term trends of marine life, our project is to record and classify fish acoustics in the Gulf of Mexico. This project has two parts, the first part is to build an acoustic signal detection algorithm to filter out the background noise from the actual fish calls with the use of high-pass filter, discrete Fourier transformation, and Teager-Kaiser energy operator. The second part is to further filter out the false positive calls as well as labeling the species of the fish with convolutional neural network. This project will provide a framework to detect and classify fish acoustics for researchers to predict the trends marine lives. 

Our team is focused on the first phase of this project.

## Project Approach
We will apply discrete Fourier transformation to out acoustic data, then we will analyze the discrete Fourier transform (DFT) data by chucks, taking the average and creating a threshold. Our algorithm will then do a second pass on our data to see if at any point the threshold has been reached. If it went over the threshold, we will record the starting and ending time.

To analyze our data more accurately, we will then use the Teager-Kaiser operator to measure the energy of our sound waves, which will provide us additional data if have encountered a fish call or not.


### Team members and their roles.
* Chao (Jack) Li - developer
* Jiashen Wang   - developer
* Ryan Wagner    - developer

# Project Schedule
## Two Key Milestones
* Create software version of our detection algorithm in MATLAB
* Translate our software solution into a hardware in Vivado HLS, this will be in real-time.
