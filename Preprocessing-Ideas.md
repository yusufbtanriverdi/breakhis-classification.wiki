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

3. *"...Preprocessing the original image data includes shrinking the images, standardizing the intensities, and extracting patches of size 50 × 50 pixels."*

Khalil, S., Nawaz, U., Zubariah, Mushtaq, Z., Arif, S., ur Rehman, M.Z., Qureshi, M.F., Malik, A., Aleid, A., & Alhussaini, K. (2023). Enhancing Ductal Carcinoma Classification Using Transfer Learning with 3D U-Net Models in Breast Cancer Imaging. Applied Sciences.

- Shrinking the images -> standardizing the intensities (probably by mean and std normalization) and creating patch sizes (dividing images into patches could augment our data too.)

4. *"Image Preprocessing and Augmentation: We have used batch size of 16, to prevent it from poor generalization. Also, smaller batch size helps in
understanding the data in early stages of training. We also have used image augmentation to artificially increase the training images from the existing images. This diversifies the quality of data available. For image data augmentation we have used the “Image Data Generator'' class from Keras deeplearning library. We have used functions like Horizontal and Vertical Flip, Rotation and Zoom Range for this purpose."*

Kushwaha, S., Adil, M., Abuzar, M., Nazeer, A., & Singh, S.K. (2021). Deep learning-based model for breast cancer histopathology image classification. 2021 2nd International Conference on Intelligent Engineering and Management (ICIEM), 539-543.

5. The article discusses the challenges of variability in histological images and proposes a two-stage preprocessing technique to improve the robustness of the classification framework and avoid overfitting. The first stage uses Retinex theory to enhance contrast, and the second stage uses a histogram-based technique to normalize the image. Specifically, the second stage uses Level Adaptive Histogram Equalization (CLAHE), which applies histogram equalization locally on equally sized tiles, clips the histogram at a predefined value, and determines the contrast enhancement for each tile based on the slope of the cumulative distribution function (CDF). Interpolation or filtering is used to minimize artifacts among neighboring tiles. The proposed preprocessing technique can improve the performance of the training and prediction stages of histopathological image analysis.

Elmannai, H., Hamdi, M., & Algarni, A.D. (2021). Deep Learning Models Combining for Breast Cancer Histopathology Image Classification. Int. J. Comput. Intell. Syst., 14, 1003-1013.

6. Here is the summary of steps described in the paper:

- Resizing
- Re-balancing the classes: A method of rebalancing the number of classes in datasets with unequal classes to avoid bias that leans towards the majority and produce false values in the model. Methods such as data augmentation, under-sampling, or over-sampling can be used to achieve this.

- Normalization
- Image Contrast Enhancement

- Multiresolution Segmentation: A method of converting pixels into superpixels using a multiresolution segmentation algorithm. This method can be used as an optimization approach to deal with large-scale breast cancer histopathological images.

- Stain Normalization: A method of normalizing breast cancer histopathological images using an algorithm that converts RGB slides to optical density (OD) and removes transparent pixels or data with lower than threshold β. The algorithm then computes singular value decomposition (SVD) for OD tuples, creates a plane from the SVD directions corresponding to the two largest singular values (higher variance), projects the values onto the plane spanned by the eigenvectors corresponding to the two largest eigenvalues, calculates the angle of each point for the first SVD direction, determines the stain concentrations by finding robust extremes, α th and (100−α) th percentiles of the angle, converts the extreme values back to OD space, and finally deconvolves the image using the determined stain vectors.

- Stain Normalization with Color Transfer Between Images: A method of normalizing histopathological images by matching the statistical color histogram of one image as the source image for another one. This method first converts the RGB to CIE LAB color space to decorrelate the channels, calculates the mean and standard deviation for each channel separately to correct the colors, and normalizes the stain pictures using the target image.

Shahidi, F., Mohd Daud, S., Abas, H., Ahmad, N.A., & Maarop, N. (2020). Breast Cancer Classification Using Deep Learning Approaches and Histopathology Image: A Comparison Study. IEEE Access, 8, 187531-187552.
