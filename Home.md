Welcome to the BreakHis Classification wiki! You can see literature review highlights here:

## Preprocessing Ideas

1. *"...the adopted architecture assumes a standard
pre-processing to demean the input image (for brightness
normalization), either subtracting a deterministic mean image
or subtracting the mean pixel value of each channel. Thus, we
compute a mean image of the all extracted patches grouping
by magnification factor. Finally, we subtract this mean image
from each input patch prior to feeding it to CNN."* 

M. Spanhol, L. S. Oliveira, C. Petitjean, and L. Heutte, "Breast cancer histopathological image classification using convolutional neural networks with small fully connected layers," in Proceedings of the International Joint Conference on Neural Networks (IJCNN), pp. 1-8, 2016.

Note that it is the same author who published the dataset. In this preprocessing flow, we have:

- Brightness normalization by subtracting mean image of the all same magnification factor. For example, Averaging 40X images array, we will have a mean image and we can subtract this image from each patch.

2. *"Initially color image is reshaped to gray scale format by applying Otsu thresholding, followed by top hat, bottom hat transform in preprocessing stage. The threshold value selected based on Ridler and calvard algorithm, extended minima transform and median filtering is applied
for doing further steps in preprocessing. For segmentation of nuclei distance transform and watershed are used. Finally, for feature extraction, two different methods are explored. Result: In binary classification benign and malignant classification is done with the highest accuracy
rate of 89.7% using ensemble bagged tree classifier. In case of multiclass classification 5-class are taken which are adenosis, fibro adenoma, tubular adenoma, mucinous carcinoma and papillary carcinoma the combination of multiclass classification gives the accuracy of 88.1% using ensemble
subspace discriminant classifier."*

Wang, J., Zhu, T., Liang, S., Karthiga, R., Narasimhan, K., & Vellaiappan, E. (2020). Binary and Multiclass Classification of Histopathological Images Using Machine Learning Techniques. J. Medical Imaging Health Informatics, 10, 2252-2258.

- This approach depends on feature extraction from segmented images of the dataset. So the preprocessing is for segmentation rather than classification. However, the thresholding process could be useful as an extra feature.

- Note that they used ensemble bagged tree classifier, and ensemble subspace discriminant classifier.

- Accuracy is higher than % 85.

3.*"...Preprocessing the original image data includes shrinking the images, standardizing the intensities, and extracting patches of size 50 × 50 pixels."*

Khalil, S., Nawaz, U., Zubariah, Mushtaq, Z., Arif, S., ur Rehman, M.Z., Qureshi, M.F., Malik, A., Aleid, A., & Alhussaini, K. (2023). Enhancing Ductal Carcinoma Classification Using Transfer Learning with 3D U-Net Models in Breast Cancer Imaging. Applied Sciences.

- Shrinking the images -> standardizing the intensities (probably by mean and std normalization) and creating patch sizes (dividing images into patches could augment our data too.)

## Results from Other studies

1. *"A voting ensemble technique that combines the estimated class probability scores from individual **support vector machine (SVM)** models is applied to increase the final accuracy. Each different model is evaluated using 10-fold cross validation. The average performance of each algorithm from random trial testing in a publicly available histopathology dataset using our method provides a maximum patch level accuracy of **98.36%** with specificity **98.73%** and sensitivity of **98.21%** which are comparable to state-of-the-art"*

Chowdhary, J., & Sankaran, P. (2022). Voting Ensemble SVM Model for Deep CNN Based Breast Histopathology Classification. 2022 IEEE 19th India Council International Conference (INDICON), 1-6.

2. Bozaba, E., Solmaz, G., Yazici, Ç., Özsoy, G., Tokat, F., Iheme, L.O., Çayir, S., Ayalti, S., Kayhan, C.K., & Ince, Ü. (2021). Nuclei Detection on Breast Cancer Histopathology Images Using RetinaNet. 2021 29th Signal Processing and Communications Applications Conference (SIU), 1-4.

- A retina net using paper. 78 % in mAP.
