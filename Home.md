# Welcome to our Design Document!

This project was completed by Alec Loftus, Mohammed Alsawi, Erin Maley, and Rohan Sethi in Dr. Wheeler's COMP383/483 class. The project was provided by Dr. Peter Kekenes-Huskey for his lab work at the Stritch School of Medicine.

## Overview
We know the shapes of proteins are vital to enabling their function. We also know that the pH environment around the protein also plays an impact in its ability to fold- the polarities of each amino acid in the protein contribute to folding and are impacted by the pH. With all this, some 30% of proteins that are coded for never fold at all. The ability and willingness to fold by nature and in different pHs can generally be predicted by sequence alone, which is what this project seeks to do.

Datasets have been provided of proteins and their folding propensities at pH 3.0 and pH 7.0 by Dr. Peter Kekenes-Huskey and his lab. By generating training and testing datasets from these for machine learning models, we will be able to evaluate each model's ability to accurately predict whether or not a protein will fold, given we know that at pH 3.0 the proteins should fold and at pH 7.0 they should be unfolded. 

To start, all features will be included in the testing. After F1 scores have been collected, modifications may be made to the datasets to test prediction accuracy with more and/or less features, depending upon when we or what Dr. Kekenes-Huskey think could be important to aid in machine learning. By the end, we will have a greater understanding of what features provide the most reliable information for the most accurate model of protein folding prediction. 

## Context
While protein folding can be predicted by sequence, knowing the tool(s) that do it best given certain relevant features is a step in the process that cannot always be applied universally. Taking the datasets provided by Dr. Kekenes-Huskey and evaluating protein folding prediction skill of various models is the first step in addressing the problem of fully predicting conformations of folded proteins. Accurately predicting folding means an at least decently accurate assessment of the degrees of rotation of the protein when it is able to fold, which means that understanding full conformation from sequence alone could be more possible than it already is.

## Goals and Non-Goals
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

## Proposed Solution
The structure of this project is less developing a full pipeline to run a number of scripts/tools and produce usable data. Instead, this project serves as a means of testing machine learning models and gauging their aptitude for predicting protein folding propensity in different pHs. Data will be initialized and prepared for each model as needed and as specified for testing. Subsets of data will be created for training that will be different and/or subset from the data that we use to test each model.

Scikit-learn will be the primary ML tool used to run the data as well as to assess accuracy of prediction. F1 scores will be generated from the precision assessing functions of the tool. Repetition of testing models with various parts of the data will help to understand the weight of each feature in predicting protein folding. Keeping a record of all of the predictions made by each tool and their F1 scores with each subset of data with any feature alterations will allow results to be verifiable and to help determine which tool(s) work the best at predicting protein folding under the circumstances outlined for us by the lab providing the project.



## Milestones

Week | Alec Loftus | Mohammed Alsawi | Erin Maley | Rohan Sethi | Deadlines/Events
:---:|:---|:---|:---|:---|:---
<sub>Week 1<br>3/13-3/17 | <sub>Read literature<br>Work on Design Doc | <sub>Begin slide work | <sub>Prepare questions for PKH | <sub>Read through code files | <sub>First group meeting!
<sub>Week 2<br>3/20-3/24 | <sub>Weekly Milestones table/slides<br>Make Design Document | <sub>Implementation Plan slides<br>Assist with Proposed Solution | <sub>Introduction Slides<br>Prepare questions for PKH | <sub>Implementation Plan slides<br>Assist with Goals & Non-Goals | <sub>Meeting w/ PKH Tuesday<br>Initial Presentation
<sub>Week 3<br>3/27-3/31 | <sub>Keep Wiki/README.md updated<br>Pull/push everything by EOD Friday for Repo check<br>Prepare 5-min presentation | <sub>Work on script for KNN & RF (training) | <sub>Comment through .ipynb code<br>Prepare presentation<br>Work on script to check accuracy | <sub>Work on DT & SVM scripts (training)<br>Split datasets | <sub>5-min Presentation<br>Repo Check #1
<sub>Week 4<br>4/3-4/7 | <sub>Test Mohammed's training code<br>Develop Proposed Solution more | <sub>Test Erin's accuracy code<br>DT model | <sub>Test Rohan's training code<br>Begin DL research | <sub>Work on script to generate more false/robust data<br>Update README to include information on the ML models used | <sub>EASTER BREAK
<sub>Week 5<br>4/10-4/14 | <sub>Work on deep learning scripts/testing<br>All pushes by EOD Friday for Repo Check #2 | <sub>Check all code thus far has been commented and pushed<br>Make and give presentation | <sub>Update wiki/weekly milestones<br>Make and give presentation | <sub>Train using deep learning models | <sub>5-min Presentation<br>Repo Check #2
<sub>Week 6<br>4/17-4/21 | <sub>Update README and comment code<br>App Note Abstract<br>Work on Deep-learning training models | <sub>Test all code for training<br>App Note Introduction | <sub>Continue work on deep learning models code<br>App Note Results | <sub>Comment code<br>App Note Implementation | <sub>Application Note Draft due<br>Cross-team hacking<br>Repo Check #3
<sub>Week 7<br>4/24-4/28 | <sub>Test Erin's deep learning code final time <br>Work on Presentation | <sub>Work on Final Presentation | <sub>Check all code<br>Overview presentation work | <sub>Work on Final Presentation | <sub>Final Presentation
<sub>Week 8<br>5/1-5/5 | <sub>Ensure all pulls go through<br>Update the Wiki final time<br> | <sub>Work on App Note<br>Update README | <sub>Work on App Note | <sub>Make sure all code has been commented | <sub>Final App Note<br>Final Project Code turned in
