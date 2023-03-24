# Welcome to our Design Document!

This project was completed by Alec Loftus, Mohammed Alsawi, Erin Maley, and Rohan Sethi as a part of Dr. Wheeler's COMP383/483 class.

## Overview:


## Context:
We know the shapes of proteins are vital to enabling their function. We also know that the pH environment around the protein also plays an impact in its ability to fold- the polarities of each amino acid in the protein contribute to folding and are impacted by the pH. With all this, some 30% of proteins that are coded for never fold at all. The ability and willingness to fold by nature and in different pHs can generally be predicted by sequence alone. This script seeks to test different machine learning models and assess their ability to predict protein folding based upon these conditions.

## Goals and Non-Goals:
<ul>
  <li>Primary Goals:</li>
    <ul>
      <li>Create scripts for training and testing a couple of ML models on synthesized protein datasets</li>
      <li>Have documented accuracy reports for various models</li>
      <li>Consider other relevant information that may be nice to have in test data (more of a scientific question/goal than programming)
    </ul>
</ul>
<ul>
  <li>Non-Goals:</li>
    <ul>
      <li>Deep learning models testing the datasets (would be nice to include for comparison but not essential for success)
      <li>We will not be determining more specific information about the protein folding other than whether it is 'folded' according to the set threshold (i.e. we won't label degree or category of folding) and the ML model's accuracy with that binary.
    </ul>
</ul>

## Proposed Solution:
The structure of this project is less developing a full pipeline to run a number of scripts/tools and produce usable data. Instead, this project serves as a means of testing machine learning models and gauging their aptitude for predicting protein folding propensity in different pHs. Data will be initialized and prepared for each model as needed and as specified for testing. Subsets of data will be created for training that will be different and/or subset from the data that we use to test each model.

Scikit-learn will be the primary ML tool used to run the data as well as to assess accuracy of prediction. F1 scores will be generated from the precision assessing functions of the tool. Repetition of testing models with various parts of the data will help to understand the weight of each feature in predicting protein folding. Keeping a record of all of the predictions made by each tool and their F1 scores with each subset of data with any feature alterations will allow results to be verifiable and to help determine which tool(s) work the best at predicting protein folding under the circumstances outlined for us by the lab providing the project.



## Milestones:

Week | Alec Loftus | Mohammed Alsawi | Erin Maley | Rohan Sethi | Deadlines/Events
:---:|:---|:---|:---|:---|:---
<sub>Week 1<br>3/13-3/17 | <sub>Read literature<br>Work on Design Doc | <sub>Begin slide work | <sub>Prepare questions for PKH | <sub>Read through code files | <sub>First group meeting!
<sub>Week 2<br>3/20-3/24 | <sub>Weekly Milestones table/slides<br>Make Design Document | <sub>Implementation Plan slides<br>Assist with Proposed Solution | <sub>Introduction Slides<br>Prepare questions for PKH | <sub>Implementation Plan slides<br>Assist with Goals & Non-Goals | <sub>Meeting w/ PKH Tuesday<br>Initial Presentation
<sub>Week 3<br>3/27-3/31 | <sub>Keep Wiki/Milestones updated<br>Work on script to initiate model<br>Make sure everything's pushed by EOD Friday for Repo check | <sub>Work on script to assess accuracy | <sub>Comment through .jpynb code<br>Prepare presentation<br>Work on script to train model | <sub>Work on script to train model | <sub>5-min Presentation<br>Repo Check #1
<sub>Week 4<br>4/3-4/7 | <sub>Test Mohammed's accuracy code | <sub>Test Rohan's training code | <sub>Test Alec's initializing code | <sub>Continue work on training code<br> Update README to include information on the ML models used | <sub>EASTER BREAK
<sub>Week 5<br>4/10-4/14 | <sub>Prepare presentation<br>All pushes by EOD Friday for Repo Check #2 | <sub>Check all code thus far has been commented and pushed | <sub>Update wiki/weekly milestones | <sub>Train using deep learning models | <sub>5-min Presentation<br>Repo Check #2
<sub>Week 6<br>4/17-4/21 | <sub>Update README and comment code<br>Pulls for Repo Check #3 | <sub>Test all code for training | <sub>Continue work on deep learning models code<br>Begin work on Final Presentation | <sub>Comment code<br>Check in with PKH | <sub>Cross-team hacking<br>Repo Check #3
<sub>Week 7<br>4/24-4/28 | <sub>Test Erin's deep learning code final time <br>Work on Presentation | <sub>Work on Final Presentation | <sub>Check all code<br>Overview presentation work | <sub>Work on Final Presentation | <sub>Final Presentation
<sub>Week 8<br>5/1-5/5 | <sub>Ensure all pulls go through<br>Update the Wiki final time<br> | <sub>Work on App Note<br>Update README | <sub>Work on App Note | <sub>Make sure all code has been commented | <sub>Final App Note<br>Final Project Code turned in
