# From-GLM-to-NN

Neural Networks: Theory and Application
The use of artificial neural networks in medical field has grown rapidly in recent years. Neural networks have been combined with traditional statistical models, including linear, logistic, and multinomial logistic regression. However, important challenges remain, particularly when outcomes do not follow normal or binomial distributions, such as count data. This motivated me to develop approaches that combine the flexibility of neural networks with the statistical foundation of traditional regression models.
I developed a series of hybrid neural-network extensions of generalized linear models (GLM) that replace the traditional linear predictor with a feed-forward neural network. For count outcomes, this led to neural-network Poisson regression and, more recently, Negative Binomial Neural Networks (NBNN). I then extended the same framework to continuous positive outcomes using a gamma distribution, resulting in Gamma Neural Networks (GNN). These models can capture non-linear effects and interactions directly from the data without requiring researchers to specify complex higher-order terms in advance, while maintaining the familiar probability distributions and likelihood-based framework of traditional regression models.
The theoretical development of this framework has been published, and we have demonstrated its application in cardiovascular disease and Alzheimer’s disease research. More recently, we finalized the NBNN and GNN models, and the corresponding manuscript is published. Overall, this work aims to bridge traditional statistical modeling and modern neural-network methods by providing flexible approaches for analyzing complex medical data while retaining a strong statistical foundation and meaningful interpretation.

Fallah N, et al. Non-linear Poisson Regression Using Neural Networks: A Simulation Study. Neural Computing and Applications 2009;18(8):939-49.

Fallah N, et al. Nonlinear Association between Serum Testosterone Levels and Coronary Artery Disease in Iranian Men. European Journal of Epidemiology 2009;24(6):297-306 (application of the neural Poisson model).

Fallah N, et al. Applying Neural Network Poisson Regression to Predict Cognitive Score Changes. Journal of Applied Statistics 2011;38(9):2051-62.

Fallah N, et al. A Machine Learning Approach to Modify the Neurocognitive Frailty Index for the Prediction of Cognitive Status in the Canadian Population. Journal of Clinical Medicine 2025; 14 (18), 6509

Fallah N, et al. Developing Nonlinear Negative Binomial and Non-linear Gamma Regressions and Non-linear Poisson Regression Using Neural Networks: A Simulation Study. Neural Computing and Applications 2026

