EC-601
Yunjie Huang
U70536658
Project 1
RSNA-MICCAI Brain Tumor Radiogenomic Classification

Problem Statement 

Malignant brain tumor is a disease with a very high fatality rate. Glioblastoma is one of the most common types of brain cancer in adults. The tumor is extremely lethal, with the median survival time of the patient being less than one year. An important step in modern treatment is to detect the genetic sequence of a patient's tumor because there is a specific gene sequence called MGMT promoter methylation. This gene sequence can greatly affect the effectiveness of different treatments. Today's doctors perform genetic sequencing by surgically extracting patients' tumor samples. This surgery not only mean a lot of pain for the patient, but it also takes a few weeks to get results. So, we hope to develop an algorithm that can detect the presence of MGMT promoter methylation from the patient's MRI image.
	
Applications

If we can train a high-accuracy model, doctors can use the new model to quickly detect the presence of MGMT promoter methylation. This will not only reduce the pain for Brain tumor patients but also can get results a few weeks earlier than traditional methods. These few weeks may increase the survival time.

Area of focus that interests you in the topic

	I will focus on training a high-accuracy model to classify the patient’s MGMT value from their MRI image.
  
Literature review
	
	In the paper “MRI to MGMT: predicting methylation status in glioblastoma patients using convolutional recurrent neural networks” author Lichy Han and Maulik R Kamdar mentioned ‘MRI image frames are grayscale, and instead of RGB channel values, each pixel is assigned a numerical value termed the Hounsfield Unit (HU), which is a measure of radiodensity’. So, they chose 20 hu as the threshold to reduce the noise of the image and limit the size of the image to 128 x 128. They made an bi-directional convolutional recurrent neural network (CRNN) architecture. The image will first go through CNN. The convolution layer will extract the important features. Then go through two layers of NN. Then the image will be converted to a vector. Then use RNN to analysis these vector and label. All these processes are based on the TensorFlow Python library. They split the MRI scans into a 70% training set, 15% validation set, and 15% test set. Their test set accuracy is around 62%.
	In another paper “MRI-Based Deep-Learning Method for Determining Glioma MGMT Promoter Methylation Status” author Yogananda and his team main focused on the T2-W1 image data. and another difference than Lichy Han and Maulik R Kamdar is Yogananda and his team use 3D-dense-UNets as a training model.  Their test set accuracy is almost 85%.


Open Source research
	On the Kaggle there is a lot of open-source code to this project. For example, ‘MRI Classification Data Pipeline [Pytorch]’ written by PRANAV AGARWAL.  His code is released under the Apache 2.0 open-source license. He did this project base on the Pytorch library. His first step is checking the data set, he wants to make sure this data set is balance. Then he creates a class named MRI data to load all the MRI images and labels. Then use the NN module in the Pytorch library to analyze this data.
	The Pytorch library he used in this project is also an open-source library in python. We can easily find PyTorch tutorials on its website. This library is a very powerful deep learning library. We can use this library in our project. 


Duplicate the results
	I think we can duplicate the result from opensource. And also because our project is a competition on the Kaggle, we can find a lot of open-source on the Kaggle, we may combine some of them to make a better result.




References 
1.	RSNA-MICCAI Brain Tumor Radiogenomic Classification
2.	Han L, Kamdar MR. MRI to MGMT: predicting methylation status in glioblastoma patients using convolutional recurrent neural networks. Pac Symp Biocomput. 2018;23:331-342. PMID: 29218894; PMCID: PMC5728677.

3.	MRI-Based Deep-Learning Method for Determining Glioma MGMT Promoter Methylation Status
C.G.B. Yogananda, B.R. Shah, S.S. Nalawade, G.K. Murugesan, F.F. Yu, M.C. Pinho, B.C. Wagner, B. Mickey, T.R. Patel, B. Fei, A.J. Madhuranthakam, J.A. Maldjian
American Journal of Neuroradiology Mar 2021, DOI: 10.3174/ajnr.A7029

