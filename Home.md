## 知识结构

* 运动目标检测
  + 光流法（支持摄像机运动的情况，算法复杂，对光源敏感）
    * 微分法（梯度法），有HS算法，LK算法
    * 基于区域的匹配法，有模板匹配法
    * 基于能量的方法
    * 基于频域的方法
  + 帧差法
  + 背景差法（算法简单，光照阴影影响）
    * 混合高斯背景建模
* 姿态估计

* 摄像机畸变矫正
  + 摄像机标定方法
    * 基于标定物的标定方法（直接线性变换方法，两步标定方法，基于平面的标定方法）
    * 摄像机自标定方法
    * 基于主动视觉的标定方法
    * **张正友平面标定法**
    * 基于 GPU 的大视场景物畸变实时校正算法（GBGC）
* 深度相机是另一大类视觉算法中需要的传感器，可以分成如下几类：
  1. TOF传感器(例如Kinect 2代)，类似昆虫复眼。成本高，室外可以使用。
  1. 结构光传感器(例如Kinect 1代)，三角定位原理，成本中，室外不能用。
  1. 双目视觉(例如Intel Realsense R200)，主动照明或被动照明，IR或可见光皆可。成本低，室外可以使用。

## 算法

### 静态场景运动目标检测
* 纹理特征
  + 原型LBP算子（OLBP）
  + 扩展LBP算子（ELBP）
  + 旋转不变的LBP算子
  + LBP纹理统一模式（ULBP）

### 物体检测问题
* Region CNN（R-CNN）
* Faster R-CNN
* YOLO
* Single Shot MultiBox Detector (SSD)

### 经典目标跟踪方法
* 产生式(generative model)
产生式方法运用生成模型描述目标的表观特征，之后通过搜索候选目标来最小化重构误差
* 判别式(discriminative model)
判别式方法通过训练分类器来区分目标和背景
* TLD（Tracking-Learning-Detection）[学习](http://blog.csdn.net/zouxy09/article/details/7893011)
* CT（Real-time Compressive Tracking）[学习](http://blog.csdn.net/zouxy09/article/details/14222605)

### 基于深度学习的物体跟踪
* DLT(NIPS2013) DLT是第一个把深度模型运用在单目标跟踪任务上的跟踪算法
* SO-DLT(arXiv2015) SO-DLT延续了DLT利用非跟踪数据预训练加在线微调的策略，来解决跟踪过程中训练数据不足的问题，同时也对DLT存在的问题做了很大的改进
* 利用现有大规模分类数据集预训练的CNN分类网络提取特征
  + FCNT(ICCV15) 主要思路是提取深度特征，之后利用相关滤波器确定最终的bounding-box
  + Hierarchical Convolutional Feature
* 利用跟踪序列预训练，在线跟踪时微调
   + MDNet(CVPR2016)
* 运用递归神经网络进行目标跟踪
   + RTT(CVPR16)
   + DeepTracking: Seeing Beyond Seeing Using Recurrent Neural Networks(AAAI16)

## 库
The Point Cloud Library (PCL) is a standalone, large scale, open project for 2D/3D image and point cloud processing.
http://www.pointclouds.org/

## 数据集

### 立体视觉
* http://vision.middlebury.edu/stereo/
* http://www.cvlibs.net/datasets/kitti/

### 人脸检测识别
* http://megaface.cs.washington.edu/
* http://vis-www.cs.umass.edu/fddb/

### 图片分类
* http://image-net.org/

### 人体行为识别
* http://crcv.ucf.edu/data/

### 行人数据库
* http://cbcl.mit.edu/software-datasets/PedestrianData.html
* http://pascal.inrialpes.fr/data/human/
* http://www.gavrila.net/Datasets/Daimler_Pedestrian_Benchmark_D/daimler_pedestrian_benchmark_d.html
* http://www.vision.caltech.edu/Image_Datasets/CaltechPedestrians/
* https://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/people-detection-pose-estimation-and-tracking/multi-cue-onboard-pedestrian-detection/
* http://www.cvlibs.net/datasets/kitti/index.php
* https://data.vision.ee.ethz.ch/cvl/aess/dataset/
* http://adas.cvc.uab.es/site/
* http://iris.usc.edu/Vision-Users/OldUsers/bowu/DatasetWebpage/dataset.html