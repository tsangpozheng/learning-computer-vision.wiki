http://www4.comp.polyu.edu.hk/~cslzhang/CT/CT.htm

论文提价的Random Measurement Matrix并没有用一个大矩阵表示，而是化身为50个Haar like特征，通过函数CompressiveTracker::HaarFeature生成。单个特征里面有2-3个矩形区域对应权重+-1，其实就是Random Measurement Matrix的非零元素。

void sampleRect(Mat& _image, Rect& _objectBox, float _rInner, float _rOuter, int _maxSampleNum, vector<Rect>& _sampleBox);
随机选择目标周围的正负例采样。

void sampleRect(Mat& _image, Rect& _objectBox, float _srw, vector<Rect>& _sampleBox);
从上一帧周围寻找待检测目标采样。

void getFeatureValue(Mat& _imageIntegral, vector<Rect>& _sampleBox, Mat& _sampleFeatureValue);
求采样的50个Haar like特征值，即降维后的表示。

void classifierUpdate(Mat& _sampleFeatureValue, vector<float>& _mu, vector<float>& _sigma, float _learnRate);
更新分类模型。

void radioClassifier(vector<float>& _muPos, vector<float>& _sigmaPos, vector<float>& _muNeg, vector<float>& _sigmaNeg,
						Mat& _sampleFeatureValue, float& _radioMax, int& _radioMaxIndex);
判定最优采样。