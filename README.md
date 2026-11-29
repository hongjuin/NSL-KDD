# NSL-KDD
Intrusion Detection Systems (IDS) are essential components in modern computer 
networks for identifying malicious activities and cyberattacks. 
In this project, you will design, implement, and evaluate machine learning-based 
intrusion detection systems using the NSL-KDD dataset. 
You will apply the complete supervised machine learning workflow, including: 

  • Data acquisition and exploration 
  • Data preprocessing 
  • Feature engineering 
  • Model training using classification algorithms 
  • Performance evaluation 
  • Result interpretation 
The NSL-KDD dataset is an improved and refined version of the original KDD Cup 1999 
intrusion detection dataset, which was generated from a simulated network environment 
resembling a U.S. Air Force Local Area Network (LAN) for evaluating intrusion detection 
systems. It was designed to address major limitations of the original dataset, such as 
excessive redundancy and biased difficulty levels between training and test sets. 
The NSL-KDD dataset contains records of simulated network connections, where each 
connection is labeled as either normal or a specific type of cyberattack. It is widely used 
for benchmarking machine learning-based IDS systems in academic research. 
Each record includes 41 network traffic features plus an additional difficulty-level 
attribute. The features represent: 

  • Basic connection attributes (e.g., protocol type, service, duration) 
  • Content-based features (e.g., failed login attempts) 
  • Traffic-based statistical features (e.g., connection counts over time windows) 
The NSL-KDD dataset contains network connection records labeled as: 

  • Normal traffic 
  • Denial of Service (DoS) – attacks that overwhelm system resources 
  • Probe attacks – reconnaissance attempts to gather network information 
  • User-to-Root (U2R) – unauthorized access escalation from user to administrator 
  privileges 
  • Remote-to-Local (R2L) – unauthorized remote access to a local machine 
The raw NSL-KDD dataset contains 23 individual attack subtypes plus Normal, with 
severe class imbalance. This means some attack subtypes have thousands of records 
while others, such as U2R and R2L, have only a handful. If you train a multiclass classifier 
directly on these 23+ labels, the model will barely learn the rare classes, i.e., it will simply 
learn to ignore them, because predicting the majority class most of the time still produces 
a deceptively high overall accuracy. However, this hides the real problem: the model will 
almost never correctly detect the rare attack types when they actually occur, meaning 
recall for those classes will be very poor. This is why the project requires you to aggregate 
all connection subtypes into the five broad categories above before training, so that each 
category has enough samples to be learned properly (see Task 3 for the full mapping). 
Read the technical papers and book chapter provided to further understand the NSL-KDD 
dataset and various machine learning algorithms for IDS. 
Files to Use :
The NSL-KDD dataset provides pre-split training and testing files: 

  • KDDTrain+.txt – pre-designated training dataset 
  • KDDTest+.txt – pre-designated testing dataset 
Each row represents one network connection record, and each column (feature) is 
separated by a comma, just like a normal CSV file.
