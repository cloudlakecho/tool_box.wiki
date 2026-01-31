# Statistics

Since 2019

Contents
Data	1  
Regression	1  
Neural Network	2   
Data and Dataset	14  
How to Evaluate	14  


### 1. Data

designing data models and data warehouses  
  &emsp; data processing automation, data quality, data governance, business intelligence, and data privacy.

Unbalanced  
Chipping, down and up sampling ( [sklearn’s `resample`](https://scikit-learn.org/stable/modules/generated/sklearn.utils.resample.html) or [TensorFlow’s tf.data sampler](https://www.tensorflow.org/tutorials/structured_data/imbalanced_data#using_tfdata) or [PyTorch’s WeightedRandomSampler](https://pytorch.org/docs/stable/data.html#torch.utils.data.WeightedRandomSampler)), merging near identical classes, nstead of treating each mistake equally, treat mistakes on rare classes as more important than mistakes on common classes. In response, we implemented focal loss à la FAIR’s [Focal Loss for Dense Object Detection](https://arxiv.org/pdf/1708.02002.pdf) paper.


#### 1-1. Regression

Linear Regression
y = x1 beta 1 + x2 beta 2
  &emsp; y: dependent variable, error, residual
  &emsp; x: independent variable, predictor
  &emsp; beta: parameter 

| [Assumption](https://people.duke.edu/~rnau/testing.htm) | Applied             | Solution(s) when unsatisfied |
|--------------                                           |-----------          |------------                  |
| Linearity                                               | between parameter   | Add new predictor            |
|                                                         |                     | Combined predictors          |
|                                                         |                     | Higher order predictor       |
| Low covariance                                          | predictor           | Lack of Fit test             |
|                                                         |                     | Principal component analysis |
| Normality	                                              | residual	        | Box-Cox power transform (log)|
| Low auto correlation	                                  | residual            | 	
| Homoscedasticity	                                      | residual 	        |

		
		 


		

		
		




Multiple Regression
II. Vladimir Putin and IQ test WAIS-IV
As a brilliant Promethean helped me understand years ago, in order to determine one’s expected IQ based on two variables (in this case money/power and height), you need to know both the correlation of money/power and height with IQ (0.4 and 0.24 respectively) but also the correlation of money/power with height, which is only about 0.13. Armed with these statistics, the following multiple regression equation can be built, which allows us to add the relative predictive power of money/power and height, independent of each other:

IQ = (IQ Z score)(15) + 99;
IQ = 1.86(15) + 99;
IQ = 127.

The standard error for this estimate would be 13.44, so we can say with 95% confidence that if Putin was administered a Russian version of the WAIS-IV, he would score anywhere from 100 to 154 (U.S. white norms), with 127 being the single most likely score. In other words, if there were many whites with the same amount of power and relative height as Putin, they would have a mean IQ of 127 with an SD of 13.44. An IQ of 127 would make Putin smarter than 96% of U.S. whites. 

#### 1-2. Support Vector Machine  
   [Support Vector Machine with Kernel Trick](https://towardsdatascience.com/the-kernel-trick-c98cdbcaeb3f)

#### 1-3. Descriptive, Inferential 

What’s the Difference Between Descriptive Statistics vs. Inferential Statistics?   
  <ul>

  The key difference between descriptive and inferential statistics is descriptive statistics aren’t used to make an inference about a broader population, whereas inferential statistics are used for this purpose. Rather than being used to report on the data set itself, inferential statistics are used to generate insights across vast data sets that would be difficult or impossible to analyze.   

  Essentially, descriptive statistics state facts and proven outcomes from a population, whereas inferential statistics analyze <ins>samplings</ins> to make predictions about larger populations.

  </ul> 

### 2. Expert Systems

Mycin using evidence combination - Looks similar to Bayes’ rule (Bayesian inference) 

Bayesian inference
P(H|E) = P(E|H) P(H) / P(E)  
  &emsp; Bayesian inference derives the posterior probability as a consequence of two antecedents: a prior probability and a "likelihood function" derived from a statistical model for the observed data. Bayesian inference computes the posterior probability according to Bayes' theorem:
- H stands for any hypothesis whose probability may be affected by data (called evidence below). Often there are competing hypotheses, and the task is to determine which is the most probable  
- P(H), the prior probability, is the estimate of the probability of the hypothesis H before the data E, the current evidence, is observed.
- E, the evidence, corresponds to new data that were not used in computing the prior probability.  
- P(H|E), the posterior probability, is the probability of H given E, i.e., after E is observed. This is what we want to know: the probability of a hypothesis given the observed evidence.  
- P(E|H) is the probability of observing E given H and is called the likelihood. As a function of E with H fixed, it indicates the compatibility of the evidence with the given hypothesis. The likelihood function is a function of the evidence, E, while the posterior probability is a function of the hypothesis, H.  
- P(E) is sometimes termed the marginal likelihood or "model evidence". This factor is the same for all possible hypotheses being considered (as is evident from the fact that the hypothesis H does not appear anywhere in the symbol, unlike for all the other factors) and hence does not factor into determining the relative probabilities of different hypotheses.  

 
 
### 3. Rules Engines


### 4. Neural Network

Machine Learning infrastructure   
  &emsp; model deployment, model evaluation, optimization, data processing, debugging     
   
Beyond Regression: New Tools for Prediction and Analysis in the Behavioral Science. Thesis (Ph. D.). Appl. Math. Harvard University in January 1974  
Convolution from Kunihiko Fukushima in 1980  
Backpropagation from Paul Werbos  in 1974  
Combining them Yann in 1988 LeNet for MNIST (Modified National Institute of Standards and Technology database) dataset  

Sigmoid
Firing rate of neuron
If saturate at either tail of 0 or 1, vanishing gradient
Why Yann LeCun came out with tanh? 
it matters for technical reasons. Basically for optimization of back propagation. 
    Having stronger gradients: since data is centered around 0, the derivatives are higher. To see this, calculate the derivative of the tanh function and notice that its range (output values) is [0,1].
The range of the tanh function is [-1,1] and that of the sigmoid function is [0,1]
    Avoiding bias in the gradients. 
Logistic function
    Inverse form of logit function
        Logit function: 
         



Gradient: del or Nabla, vector output
Divergence: scalar output 
Curl: vector output
Divergence: We also have a physical interpretation of the divergence. If we again think of F→ as the velocity field of a flowing fluid then divF→ represents the net rate of change of the mass of the fluid flowing from the point (x, y, z) per unit volume. This can also be thought of as the tendency of a fluid to diverge from a point. If divF→=0 then the F→ is called incompressible.

The Laplace operator is then defined as, ∇2 = ∇⋅∇
The Laplace operator arises naturally in many fields including heat transfer and fluid flow.

If F→ is defined on all of R3 whose components have continuous first order partial derivative and curlF→=0 then F→ is a conservative vector field

 
Cost to Go from Hamilton Jacobian Belman equation
J(θ0, θ1) = 1/2m Σ (i = 1 ~ m) (hθ(xi) – yi)2

Gradient descent algorithm in Python





Vanishing gradient
Solution is rectified linear unit, which could accelerate conversion, less processing than tanh and sigmoid, but neuron could be zero and stay at zero 
    So avoid zero, Leaky rectified linear unit
        But we haven’t seen benefit, so Maxout, which is        , but this increase number of neuron by double
 
One epoch should contain dataset size / batch size steps like 20,000 / 100 steps
 

If your data is ordinal, like 1>2>3>4>5, you can use a right censored Poisson/binomial distribution, and the probability mass function will give you unimodal probabilities, if that is more accurate than a SoftMax.

Precision: true positive over true positive and false positive  
Recall: true positive over true positive and false negative  
&emsp; Precision measures how often an instance that was predicted as positive that is actually positive, while recall measures how often a positive class instance in <u>the dataset</u> was predicted as a positive class instance by the classifier.

F1 score: two times of multiplication of precision and recall over sum of precision and recall  
  &emsp; F1 Score = 2 (Precision x Recall) / (Precision + Recall)      
  &emsp; Some said it is a geometric mean     

  &emsp; Geometric Mean vs. Arithmetic Mean    

  &emsp; The geometric mean is better suited than the arithmetic mean to find the central tendency, or average, in a set of values when the relationship across the given set of values is non-linear or exponential. The arithmetic mean will work well to find the central tendency in a given set when the relationship between values is linear, or additive.

Accuracy  
  &emsp; acccuracy = (TP + TN) / (TP + FP + TN + FN)   
  &emsp; [Equation 3.7 from IMBALANCED DATASETS: FROM SAMPLING TO CLASSIFIERS T. Ryan Hoens and Nitesh V. Chawla](https://www3.nd.edu/~dial/publications/hoens2013imbalanced.pdf)  

  &emsp; mAP (Mean Average Precision)  

  &emsp; Its use is different in the field of Information Retrieval and Multi-Class classification (Object Detection) settings.  

  &emsp; To calculate it for Object Detection, you calculate the average precision for each class in your data based on your model predictions. Average precision is related to the area under the precision-recall curve for a class. Then Taking the mean of these average individual-class-precision gives you the Mean Average Precision.  
  
  
##### Logistic Regression
[Image classification example](https://scipython.com/blog/logistic-regression-for-image-classification/)  

##### Classification choice  

wave height? Dynamic Mode Decomposition?   

e-mail marketing case  
order like good ok bad – logistic regression  
multi class – logistic regression  
    
decision tree - robust on outlier, no scaling, overfit    
random forest – robust on outlier, no scaling, overfit    
logistic regression? not working?   
  &emsp; → random forest? not working?  
  &emsp;&emsp; → gradient boosting  
time series - [ARIMA by Bob Nau](https://people.duke.edu/~rnau/411arim3.htm) stands for combination of Autoregressive (AR) and Moving Average (MA) approaches within building a composite model of the time series, exponential smoothing, LSTM, RNN, GRU, attention mechanism, encoder decoder

  <ul>

  GAM: A generalized additive model is a type of generalized linear model that uses smooth functions to model the relationship between predictor variables and the response variable.   
  GLM: A generalized linear model is a statistical model that describes the relationship between a response variable and explanatory variables. GLMs can handle different types of responses, including binary, count, and continuous data.    
  AR: An autoregressive model uses a device's camera to track a user's movements and body shape, and then superimposes virtual objects on the user's image in real time.   

  GAM and GLM steps   
    Both GAMs and GLMs involve specifying the distribution of the response variable, the systematic component, and the link between the two.   

  GAMs can be considered a general case of regression analysis, with GLMs being a special case.   

  GAM and AR in practice   
    GAMs can be used with autoregressive terms to model data. For example, GAMAR(3) can provide a better fit than GAM by using both ACF and PACF to estimate the model.   

  </ul>

encoder (auto encoder) with normal class only – anomaly (this is my own opinion from PatchCore and Fairness Aware Outlier Detection episode from Data Skeptic)  
because encoder make an internal representation defined by the bottleneck layer

AdaBoost  
  &emsp; Bagging many parallel trees and each tree given portion of dataset and attribute (can be duplicate)   
Boosting many sequential trees (gradient boosting)  

 

Gradient boosting    
  &emsp; Next tree may choose misclassified dataset and attribute of current tree. XGBoost use the group of week learners than the strongest learner (strongest learner are Random Forest, Bagging)    
 

 


Classification    
| No of class  | Last layer  | [loss function](https://stats.stackexchange.com/a/186719/183249) | example |     
| -----        |  -----      | -----                                                            |-----    |   
| More than 2  | soft max    | cross entropy                                                    |         |  
| More than 2  |  linear     | square                                                           |  Yolo   |  
| 2            | sigmoid     | binary cross entropy                                             |         |  

Cross Entropy: H(p,q)-∑_(x ∈ X)▒〖p(x)log⁡〖q(x)〗 〗
    H unit: nats
    If log is base 2: bits
    p: true probability
    q: predicted probability

Soft Max
 

Improve generalization
Regularization
scaling
Batch normalization
Early stopping
Data augmentation 
Pruning – decision tree, random forest

Minor opinion: bias in training dataset, anomaly, outlier, less feature, less parameter in neural network, reducing classes, more neuron layers?
Sigmoid is firing rate neuron, so if the gradient vanished, which mean it reach learning capacity. we may reduce or increase layer, change structure. Other activation function doesn’t look like firing neuron 

Statistical vs neural network
Minimize structural risk
Rework loss function
Kernel stable, unbiased and soft margin

More layer

##### High False Positive

Bimodal Distribution  
  
  &emsp;  Histogram of two classes (blue has many in red region)  

Negative class doesn’t have much variation (model has not seen such kind of data while training) - retrain your model and this time put that data which is being predicted as false-positive into your negative class of training dataset by [Kartik Yadav](https://www.quora.com/profile/Kartik-Yadav-106) (studied at Indian Institute of Science Education and Research, Bhopal)

Either not trained well (not complete) or totally wrong. You should check by 
[Ke Wu](https://www.quora.com/profile/Ke-Wu-2) (A curious fitter):
1. The training loss, to see if they are decreasing
2. Use a logistic regression to see what happens (LR is the simplest form of a ANN)
3. Check with other techniques like RF, Support Vector Machine
4. check if you actually has a lot of duplicate data
5. Finally, ANN is normally better with scaled features (Z score or scale to [0,1]).

Decrease the learning rate and use a cost-sensitive update by Abhishek Shivkumar (Research Engineer - Deep Learning)   

Cost-Sensitive Updating assigns different cost values for the misclassification of the samples
 

##### Convolution
Convolution from Kunihiko Fukushima  
Backpropagation from Paul    
  &emsp; Beyond Regression: New Tools for Prediction and Analysis in the Behavioral Science. Thesis (Ph. D.). Appl. Math. Harvard University in January 1974  
Combining them Yann  
Convolutional neural networks, also called ConvNets, were first introduced in the 1980s by Yann LeCun (with Yoshua Bengio at AT&T Shannon Lab in Red Bank, New Jersey), a postdoctoral computer science researcher. The standard reference for CNNs is from 1998/9 by LeCun et al., “Object Recognition with Gradient Based Learning”. LeCun had built on the work done by Kunihiko Fukushima (Kyoto University), a Japanese scientist who, a few years earlier, had invented the neocognitron, a very basic image recognition neural network. In 1980:

  &emsp; K. (Kunihiko) Fukushima. Neocognitron: A self-organizing neural network model for a mechanism of pattern recognition unaffected by <ins>shift in position</ins>. Biological Cybernetics, 36(4): 93-202, 1980.

  &emsp; The neocognitron was based on the idea of simple and complex cells. If you look closely, you will see that the simple cells basically perform a convolution and the complex cells perform <ins>average pooling</ins>. 

It is because backprop, as a method to train multi-layer nets and back propagation by Paul Werbos (Harvard University), Bryson & Ho, etc in 1947. The early version of CNNs, called LeNet (after LeCun), could recognize handwritten digits. CNNs found a niche market in banking and postal services and banking, where they read zip codes on envelopes and digits on checks.

[Object Recognition with Gradient-Based Learning by Yann LeCun, Patrick Haffner, Leon Bottous, Yoshua Begio at AT&T Shannon Lab)](http://yann.lecun.com/exdb/publis/pdf/lecun-99.pdf)
 
YOLO  

  <ul>

  [Implementation in one file](https://raw.githubusercontent.com/experiencor/keras-yolo3/master/yolo3_one_file_to_detect_them_all.py) from [how to perform object detection with YOLO3 in Keras](https://machinelearningmastery.com/how-to-perform-object-detection-with-yolov3-in-keras/)
  load pre trained weight -> train entire neural network with only new labels - this might require large dataset
  load pre trained weight -> train entire neural network with added label group like new number top of existing - this worked with small dataset

  </ul>

ResNet  
Residual Neural Network  
Tensor dimension reduction method to add input layer to processed layers  
  &emsp; Max pool, kernel stride, kernel size  
Since AlexNet, the state-of-the-art CNN architecture is going deeper and deeper. While AlexNet had only 5 convolutional layers, the VGG network and GoogleNet (also codenamed Inception_v1) had 19 and 22 layers respectively.  
Deep networks are hard to train because of gradient problem — as the gradient is back-propagated to earlier layers, repeated multiplication may make the gradient infinitively small. As a result, as the network goes deeper, its performance gets saturated or even starts degrading rapidly. Before ResNet, there had been several ways to deal the vanishing gradient issue, for instance, adds an auxiliary loss in a middle layer as extra supervision. 
  &emsp; C. Szegedy, W. Liu, Y. Jia, P. Sermanet, S. Reed, D. Anguelov, D. Erhan, V. Vanhoucke, and A. Rabinovich. Going deeper with convolutions. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pages 1–9,2015.
  
Recurrent Neural Network  
As the name recurrent, like recursive algorithm, it will read an entire sentence from the first word and come back to the first operation.
[Recurrent Sequence to Sequence](https://keras.io/examples/nlp/lstm_seq2seq/) (RNN Encoder-Decoder)  
LSTM Long Short-Term Memory  
  &emsp; Build long term memory from short term memory  
  &emsp; The unit is called a long short-term memory block because the program is using a structure founded on short-term memory processes to create longer-term memory.  
  &emsp; Three gates: forget, remember, decision of usage/retain of current information   
GRU  
  &emsp; Two gates: forget, remember

Attention Mechanism  
[Bahdanau and Lou](https://blog.floydhub.com/attention-mechanism/#bahdanau-att)

Transfer Learning and Fine Tuning

  <ul>

  [example code](https://www.tensorflow.org/tutorials/images/transfer_learning)   
  transfer: freeze entire feature extraction, train classification layer (dense along with bath norm for MobileNet)    
  fine tuning: freeze low feature extraction (simple and generic), train (specific feature) layers     
  
  </ul>

#### GAN Generative Adversarial Network
  <ul>
  
  [CleverHans](https://github.com/cleverhans-lab/cleverhans/tree/master/cleverhans/tf2/attacks)     
    &emsp; Projected Gradient Descent attack  
    &emsp; simultaneous perturbation stochastic approximation (SPSA)   
    &emsp; [Unsupervised Adversarial Attack](https://arxiv.org/abs/1907.05793)

  </ul>



### 10. GPT  

Generative Pre-Training  

  &emsp; [mini GPT 3 code](https://github.com/keras-team/keras-io/blob/master/examples/generative/text_generation_with_miniature_gpt.py)  

  <ul>

  The GPT architecture implements a [deep neural network](https://en.wikipedia.org/wiki/Deep_neural_network), specifically a [transformer](https://en.wikipedia.org/wiki/Transformer_(machine_learning_model)) model,[<sup>9</sup>](https://en.wikipedia.org/wiki/GPT-2#cite_note-gpt1paper-9) which uses attention in place of previous recurrence- and convolution-based architectures.[<sup>10</sup>](https://en.wikipedia.org/wiki/GPT-2#cite_note-attention-10)[<sup>11</sup>](https://en.wikipedia.org/wiki/GPT-2#cite_note-attentionRNNs-11) Attention mechanisms allow the model to selectively focus on segments of input text it predicts to be the most relevant.[<sup>12</sup>](https://en.wikipedia.org/wiki/GPT-2#cite_note-jointly-12)[<sup>13</sup>](https://en.wikipedia.org/wiki/GPT-2#cite_note-effective-13) This model allows for greatly increased [parallelization](https://en.wikipedia.org/wiki/Parallel_computing), and outperforms previous benchmarks for RNN/CNN/LSTM-based models.[<sup>9</sup>](https://en.wikipedia.org/wiki/GPT-2#cite_note-gpt1paper-9)  
  
  loss function: Sparse Categorical Crossentropy     
 
    ```
    loss_fn = tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True)
    # No loss and optimization based on word embeddings from
    #   transformer block
    ```

  </ul>

Only decoder? 

Transformer Model    
  &emsp; [example code from mini GPT 3](https://github.com/keras-team/keras-io/blob/master/examples/generative/text_generation_with_miniature_gpt.py#L82)   
  &emsp; feed forward, encoder and decoder       

Encoder and decoder

Later   
  &emsp; only the Decoder block (or a stack of decoder-like layers) of the Transformer is the Generative Pre-trained Transformer (GPT) series.  
  &emsp; [Improving Language Understanding by Generative Pre-training](https://cdn.openai.com/research-covers/language- unsupervised/language_understanding_paper.pdf) (OpenAI 2018, Iiya Stuskever: one of AlexNet authors, Jewish, University of Toronto) 
  &emsp;&emsp; unsupervised pre training, decoder only for generation, scaling up 

BERT

  <ul>   

  Bidirectional Encoder Representations from Transformers (Google, 2018)   
  RNN Encoder-Decoder     
  Only encoder? using only the Encoder block for tasks like classification and question answering (where understanding context in both directions is crucial)   
  Based on Transformer  

  </ul>

ChatGPT  
  &emsp; only the Decoder block (or a stack of decoder-like layers) of the Transformer is the Generative Pre-trained Transformer (GPT) series.    
  &emsp; Using GPT-3, trained with cleaner dataset and manual feedback, score adjusting

Word2Vec (Word to Vector)   
Word2Query  

Token to Vector and NER  
[THiNC](https://thinc.ai/docs/api-model) (spaCy bare bone)    
spaCy English Web Text Small model    

  <ul> 
 
  tok2vec, tagger, parser, sentencizer(?), attribute_ruler, lemmatizer, ner  
  &emsp; tok2vec is from [Hash Embedded CNN](https://spacy.io/api/architectures#HashEmbedCNN) [ref](https://spacy.io/api/tok2vec#config)   
  &emsp; [sentencizer](https://spacy.io/api/sentencizer)                
  &emsp; Ner (NER) is from [Entity Recognizer](https://spacy.io/api/entityrecognizer), which is [Transition Parser](https://spacy.io/api/architectures#TransitionBasedParser)    

  </ul> 


Definition and Practice

  <ul>

  Detection: ability to distinguish an object from the background <br>  
  Recognition: ability to classify the object class (animal, human, vehicle, boat …) <br>  
  Identification: ability to describe the object in details (a man with a hat, a deer, a Jeep …) <br>   

  </ul>

https://deepai.org/


Collection     
https://huggingface.co/models     
NLP (Natural Language Process)    
  &emsp; https://github.com/huggingface/transformers    
  &emsp; https://github.com/YoongiKim/transformers     

Limitation     
Weak for outlier, if the dataset isn’t normal distribution in feature vector space, it looks like poor in generalization    
Hallucination    

  <ul>

  "medical benefits of Swiss cheese" an LLM generating an answer that is grammatically correct and semantically plausible within the context of language patterns, but completely detached from factual reality. 
  plausibility, lack of real world grounding, confabulation (invent specific but false, benefits, attribute generic benefits, sound authoritative) 
  How be generated   
    data scarcity for the specific query, pattern mathcing over fact checking, filling the blank

  </ul>

Trendy   
Paper with Code: method with highest accuracy in numerous dataset 


### 11. Multi Modal
 
  <ul>
  
  [Tabular, textual, imagery example:](https://medium.com/@dave.cote.msc/hybrid-multimodal-neural-network-architecture-combination-of-tabular-textual-and-image-inputs-7460a4f82a2e)

   ```
   x = keras.layers.concatenate([fine_tuned_inceptionv3_layer.output, 
     fine_tuned_glove_bilstm_att_layer.output,
     fine_tuned_structured_layer.output]
   )
   x = Dense(50, activation='relu', name='dense_hidden_final')(x)
   last_layer = Dense(1, activation='linear')(x)
   model = keras.Model(inputs=[fine_tuned_inceptionv3_layer.input, 
     fine_tuned_glove_bilstm_att_layer.input,
     fine_tuned_structured_layer.input
     ], 
     outputs=[last_layer]
   )
   ```

  </ul>

### 20. Data and Dataset

[Dataset collection](https://huggingface.co/datasets)   

That the validation dataset is predominately used to describe the evaluation of models when tuning hyperparameters and data preparation, and the test dataset is predominately used to describe the evaluation of a final tuned model when comparing it to other final models.

That the notions of validation dataset and test dataset may disappear when adopting alternate resampling methods like k-fold cross validation, especially when the resampling methods are nested.

Unstructured data could be converted to JSON file and read in SQL database, which is searchable
Structured data is for engineer it is callable and business person searchable, reachable to old information
Unstructured data is data stored in its native format and not processed until it is used, which is known as schema-on-read

ETL    
  &emsp; Stream ► Postgre ► JSON ► S3 ► PySpark    
  &emsp;&emsp; example: Combine two tables with different time format and show one customer transaction history   
  &emsp;&emsp; CSV using PySpark

Data Mining

  <ul>
  web scraping: BeautifulSoup, Selenium
  </ul>

### How to Evaluate  

It is one of the most important evaluation metrics for checking any classification model's performance. It is also written as AUROC (Area Under the Receiver Operating Characteristics)

RMSE = √ (∑ (yi - yhati)2) / (N - P)

The metric (RMSLE) 
The Root Mean Squared Log Error (RMSLE) can be defined using a slight modification on sklearn's mean_squared_log_error function, which itself a modification on the familiar Mean Squared Error (MSE) metric.

The formula for RMSLE is represented as follows:

RMSLE =  √ 1/n ∑i=1~n (log(pi+1) − log(ai+1))2

  <ul>   

  Where:   
  n  is the total number of observations in the (public/private) data set   
  pi  is your prediction of target    
  ai  is the actual target for  i    
  log(x)  is the natural logarithm of  x, which is loge(x)     
 
  </ul>

Augmented Retrieval Generative   
  &emsp; relevant, accuracy, natural 


### Safety  

Dan Hendrycks: Natural Selection Favors AIs over Humans


### Computer Tool

Machine learning tools in C++ language: 
  &emsp; [MLPack](https://github.com/mlpack)   
  &emsp; [Shogun](https://github.com/shogun-toolbox/shogun)   


## Report

[Neural network training](https://wp.nyu.edu/kennethwang/2020/03/22/week05-machine-learning-model-definingtraining-report/)  

