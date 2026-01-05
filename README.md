<h2>TensorFlow-FlexUNet-Image-Segmentation-Satellite-Imagery-Deforestation  (2026/01/05)</h2>
Toshiyuki Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b></b> based on our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a> 
(TensorFlow Flexible UNet Image Segmentation Model for Multiclass) , 
and a 512x512 pixels <a href="https://drive.google.com/file/d/1NviSgXIxjmLk3bKdMBpkum-kneQtdHR3/view?usp=sharing">
Augmented-Deforestation-ImageMask-Dataset.zip </a> which was derived by us from
<br><br>
<b>dataset_shaffled_8_04_2021</b>  
<a href="https://drive.google.com/drive/folders/1z96jnNwC0NSxggXsBcfnmoe-FiniOr-t">
https://drive.google.com/drive/folders/1z96jnNwC0NSxggXsBcfnmoe-FiniOr-t</a>
<br><br>

<b>Data Augmentation Strategy</b><br>
To address the limited size of images and masks of the original <b>dataset_shaffled_8_04_2021</b>, which contains 322  images and their corresponding masks  respectively,
we generated  the  Augmented dataset by using our <a href="https://github.com/sarah-antillia/Image-Distortion-Tool"> Image-Distortion-Tool</a>
and <a href="https://github.com/sarah-antillia/Barrel-Image-Distortion-Tool">
Barrel-Image-Distortion-Tool</a>.
<br><br> 

<hr>
<b>Actual Image Segmentation for Deforestation Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<b>rgb_map = {Forest:green, Deforestation:red, Other: blue }</b>
<br><br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10268.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10268.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10268.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10042.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10042.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10042.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10242.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10242.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10242.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from <br><br>
<b>dataset_shaffled_8_04_2021</b>  
<a href="https://drive.google.com/drive/folders/1z96jnNwC0NSxggXsBcfnmoe-FiniOr-t">
https://drive.google.com/drive/folders/1z96jnNwC0NSxggXsBcfnmoe-FiniOr-t</a>
<br><br>
<a href="https://github.com/BioWar/Satellite-Image-Segmentation-using-Deep-Learning-for-Deforestation-Detection">
Satellite-Image-Segmentation-using-Deep-Learning-for-Deforestation-Detection</a>

<br><br>
The following explanation was taken from 
<a href="https://github.com/BioWar/Satellite-Image-Segmentation-using-Deep-Learning-for-Deforestation-Detection/blob/main/Dataset/README.md">
https://github.com/BioWar/Satellite-Image-Segmentation-using-Deep-Learning-for-Deforestation-Detection/blob/main/Dataset/README.md</a><br><br>
<b>Background</b><br>
Dataset was created by parsing areas of Ukrainian forestries using PyAutoGui and Google Earth Pro, the task required high-quality images and usage of 
such datasets as Landsat was not good enough. <br>
The program has gathered 322 images from three different regions. Images contain not only areas with forest or deforestation, but areas with roads, 
villages located inside the forest, open sources of water like rivers, and ponds. <br>
To make our model more robust and predict areas of deforestation more accurately. Without the third class, our prediction would be correct only 
with images that contain forest, and deforestation. Images were cropped to the size 512x512 pixels and saved with the corresponding masks in Google Cloud Storage.
<br>
<br>
<b>License</b><br>
Unknown
<br>
<br>
<h3>
2 Deforestation ImageMask Dataset
</h3>
 If you would like to train this Deforestation Segmentation model by yourself,
please down load our 
<a href="https://drive.google.com/file/d/1NviSgXIxjmLk3bKdMBpkum-kneQtdHR3/view?usp=sharing">
Augmented-Deforestation-ImageMask-Dataset.zip </a> on the google drive,
expand the downloaded, and put it under <b>./dataser</b> folder to be.<br>
<pre>
./dataset
└─Deforestation
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Deforestation Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Deforestation/Deforestation_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorflowFlexUNet Model
</h3>
 We trained Deforestation TensorflowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Deforestation/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Deforestation and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorflowFlexUNet.py">TensorflowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False

num_classes    = 3

base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8

dropout_rate   = 0.05
dilation       = (1,1)
</pre>

<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b></b><br>
<b>RGB color map</b><br>
rgb color map dict for Deforestation 1+1 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
;Deforestation 3 classes
;                 green,      blue,       red
rgb_map = {(11,195,72):0, (51,15,200):1, (226,19,15):2 }       
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
epoch_changeinfer        = False
epoch_changeinfer_dir    = "./epoch_changeinfer"
num_infer_images         = 6
</pre>
By using this epoch_change_infer callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (38,39,40)</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (78,79,80)</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was terminated at epoch 80.<br><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/train_console_output_at_epoch80.png" width="880" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Deforestation/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Deforestation/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Deforestation</b> folder,<br>
and run the following bat file to evaluate TensorflowFlexUNet model for Deforestation.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/evaluate_console_output_at_epoch80.png" width="880" height="auto">
<br><br>Image-Segmentation-Deforestation

<a href="./projects/TensorFlowFlexUNet/Deforestation/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this Deforestation/test was  low, and dice_coef_multiclass high as shown below.
<br>
<pre>
categorical_crossentropy,0.0298
dice_coef_multiclass,0.9834
</pre>
<br>
<h3>5 Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Deforestation</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for Deforestation.<br>
<pre>
>./3.infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Deforestation/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Deforestation Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<b>rgb_map = {Forest:green, Deforestation:red, Other: blue }</b>
<br>
<br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10255.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10255.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10255.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10040.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10055.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10055.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10055.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/10268.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/10268.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/10268.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/barrdistorted_1001_0.3_0.3_10235.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/barrdistorted_1001_0.3_0.3_10235.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/barrdistorted_1001_0.3_0.3_10235.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/images/barrdistorted_1002_0.3_0.3_10001.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test/masks/barrdistorted_1002_0.3_0.3_10001.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Deforestation/mini_test_output/barrdistorted_1002_0.3_0.3_10001.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1.  An attention-based U-Net for detecting deforestation within satellite 
sensor imagery</b><br>
David John, Ce Zhang<br>
<a href="https://www.sciencedirect.com/science/article/pii/S0303243422000113">https://www.sciencedirect.com/science/article/pii/S0303243422000113</a>
<br>
<br>
<b>2.  FOREST SEMANTIC SEGMENTATION BASED ON DEEP LEARNING USING 
SENTINEL-2 IMAGES </b><br>
C. Hızal,  G. Gülsu, H. Y. Akgün,  B. Kulavuz, T. Bakırman, A. Aydın, B. Bayram<br>
<a href="https://isprs-archives.copernicus.org/articles/XLVIII-4-W9-2024/229/2024/isprs-archives-XLVIII-4-W9-2024-229-2024.pdf">
https://isprs-archives.copernicus.org/articles/XLVIII-4-W9-2024/229/2024/isprs-archives-XLVIII-4-W9-2024-229-2024.pdf</a> 
<br><br>
<b>3. TransU-Net++: Rethinking attention gated TransU-Net for deforestation mapping</b><br>
Ali Jamali, Swalpa Kumar Roy, Jonathan Li, Pedram Ghamisi <br>
<a href="https://www.sciencedirect.com/science/article/pii/S1569843223001541">https://www.sciencedirect.com/science/article/pii/S1569843223001541</a>
<br><br>
<b>4. ForestNet: Classifying Drivers of Deforestation in Indonesia using Deep Learning on Satellite Imagery</b><br>
Jeremy Irvin,  Hao Sheng,  Neel Ramachandran, Sonja Johnson-Yu, Sharon Zhou, Kyle Story,<br>
Rose Rustowicz, Cooper Elsworth, Kemen Austin, Andrew Y. Ng<br>
<a href="https://arxiv.org/pdf/2011.05479">https://arxiv.org/pdf/2011.05479</a>
<br><br>

<b>5. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>
<b>6. TensorFlow-FlexUNet-Image-Segmentation-Satellite-Imagery-Amazon-Forest</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Satellite-Imagery-Amazon-Forest">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Satellite-Imagery-Amazon-Forest
</a>
<br>
<br>

