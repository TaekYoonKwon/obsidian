Despite successes with [[Convolutional Neural Networks (CNN)]] in image classification, transferring the same level of success object detection faced major hurdles. One of which was that the CNN architecture by design looks at the image as a whole - which performs alright when the fully connected layer processes and reduces the dimension of the input image down to a vector or scalar.
However, for **regression** problems, which is trying to predict **continuous spatial quantities** like a bounding box around an object (x,y,h,w), CNN performed poorly on more complex datasets which may contain multiple same objects in the image. So there had been some attempts to try and implement a sliding window which may not be effective depending on the structure of the higher layers in the network. If they have large receptive fields and high strides, there is a significant loss of resolution. Additionally, sliding window cannot account for dynamic aspect ratio.
>[!NOTE] Regression OR Classification Problem
> Mathematical regression is trying to learn the relationship between input data and the **output data in continuous space $\mathbb{R}$**. 
> For object localisation, it is a **regression problem** because the objective is to predict the parameters of the boundary box for the object (x, y, h, w) in **continuous pixel location**. 
> For image classification, it is a **classification problem** because the output space is in **discrete, finite set of categories**

## R-CNN Structure
The overarching structure of R-CNN comprises of three modules:
1. **Region Proposal Module**
- Selective search, constrained parameteric min-cuts (CPMC) etc, R-CNN is agnostic to whatever the region proposal method.
2. **Large CNN which extracts a fixed-length feature vector** from each region
- From the proposed region, it warps all pixels to the required size from the CNN. Conventional CNN requires the input to be of a fixed size.
- This is the simplest method, and future designs have improved on this using various methods.
>[!NOTE] CNN without the final Fully Connected Layer
>To apply the class specific linear [[Support Vector Machine (SVM)]]s which allows for fine-tuning on top of original training, R-CNN utilises CNN without the final FC layer to get the feature vector, then apply class-specific linear SVMs for classification. 

3. **Class-specific linear SVMs**
- For each class, the extracted feature vector from the CNN is scored.
- There will be one score for each region per class, and non-maximum suppression is applied for each class to reject regions with high IoU.
>[!NOTE] Why separate linear SVM classifier at all?
>The main reason the authors introduced the separate classifier was because they found that while training, there is a very few examples of the exact ground-truth bounding box and hence CNNs trained on the exact bounding boxes became severely overfit. 
>To prevent CNN overfit, they loosened the criteria to IoU > 0.5, which stopped overfitting but now the output from the final classifying layer became sloppy.
>As a fix, they connected a much smaller, linear SVM classifier which is not prone to overfitting on a smaller scale of data, to function as a strict classifier. 

>[!WARNING] Skills issue..
>In a successive paper, [[Fast R-CNN]], it was demonstrated that the separate classifier is not needed, and a properly trained network can effectively detect objects.
## Fine-Tuning CNN & Training Classifiers
As the first layer of training, the final classification layer is replaced with randomly initialised classification layer with N+1 dimension, where N is the number of objects, then plus one for background.
The positive and negative examples are defined differently, where the CNN defines any box with IoU > 0.5 as positive so that CNN can learn the features in a loose manner. Then for the linear SVM classifier, they use only the exact bounding box as positive, and IoU < 0.3 as negative, with **Hard Negative Mining**, which explicitly hunts for the hardest false-positive and forcing the SVM margin to reject them.

## Bounding Box Regression
From the initially proposed regions, after classifying them with the classifiers, a class-specific bounding box regressor can be designed to further refine the bounding boxes. 
For training the regressor, the input is defined as a pair $$\{(P^i,G^i)\}_{i=1,\dots,N}$$where $P^i=(P^i_x,P^i_y,P^i_w,P^i_h)$, specifying the proposal $P$'s centre pixel coordinates and also the width and height in pixels. Likewise, for each proposal, the corresponding ground truth's box is denoted as $G$. The goal for the training is to learn the transformation which maps a proposed box $P$ to a ground-truth box $G$.

We parameterise the transformation function as: $$\begin{align*}
d_x(P) & \text{ - translation of the center of P's bounding box} \\d_y(P) & \text{ - translation of the center of P's bounding box}
\\d_w(P) & \text{ - log-space translation of the width of P's bounding box}
\\d_h(P) & \text{ - log-space translation of the height of P's bounding box}
\end{align*}$$ Then to transform proposal $P$ into $G$, the transformation goes:$$
\begin{align*}
\hat{G}_x&=P_wd_x(P)+P_x \\
\hat{G}_y&=P_hd_y(P)+P_y \\
\hat{G}_w&=P_w\exp{(d_w(P))} \\
\hat{G}_h&=P_h\exp{(d_h(P))}
\end{align*}
$$