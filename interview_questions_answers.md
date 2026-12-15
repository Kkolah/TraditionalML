# Machine Learning Interview Questions and Answers

Study guide for the 11 numbered learning notebooks in this folder. Answers are
short interview-style responses; expand them with examples when practicing.

## 1. Classification

### What is the difference between classification and regression?
Classification predicts a discrete class or class probability, such as spam vs.
not spam. Regression predicts a continuous value, such as a house price.

### Why can accuracy be misleading, and which metrics would you use instead?
With imbalanced classes, a model can achieve high accuracy by always predicting
the majority class while missing the minority class. I would inspect the
confusion matrix and choose precision, recall, and F1 based on the cost of false
positives versus false negatives. ROC AUC evaluates how well scores rank
positives above negatives across thresholds.

### How does logistic regression produce probabilities?
It computes a linear score, `z = w · x + b`, then applies the sigmoid function
for binary classification. The output is a probability between 0 and 1; a
decision threshold converts it into a class prediction. Multiclass logistic
regression commonly uses softmax.

### What is cross-entropy loss?
Cross-entropy penalizes a model when it assigns low probability to the true
class. It encourages accurate, well-calibrated probability estimates and is a
standard classification training objective.

### How do you avoid data leakage when scaling features?
Split the data first. Fit the scaler using only the training features, then use
that fitted scaler to transform both training and test features. The test set
must not influence preprocessing or model fitting.

## 2. Regression

### Compare MSE and MAE.
MSE squares residuals, so large errors receive disproportionately high
penalties; it is smooth and commonly used for optimization. MAE penalizes errors
linearly and is less sensitive to outliers. RMSE is the square root of MSE and
is expressed in the target's units.

### What does R² measure, and can it be negative?
R² compares the model's squared error with the error from predicting the
training-target mean. It measures improvement over that baseline, not simply
the fraction of predictions that are correct. On held-out data it can be
negative if the model performs worse than the mean-prediction baseline.

### What is Ridge regression?
Ridge is linear regression with an L2 penalty on the size of the coefficients.
The penalty discourages very large weights, which can reduce variance and
overfitting, especially when predictors are correlated. The regularization
strength controls the trade-off between fit and coefficient shrinkage.

### Why inspect residuals?
Residuals are the differences between observed and predicted values. Their
plots can reveal systematic errors, nonlinearity, changing error variance, or
outliers that a single summary metric would hide.

## 3. Decision Trees

### How does a decision tree choose a split?
It considers candidate features and thresholds, then chooses a split that most
reduces impurity. For classification, common impurity measures include Gini
impurity and entropy; the reduction is often described as impurity decrease or
information gain.

### What is Gini impurity?
For class proportions `p_k`, Gini impurity is `1 - sum(p_k²)`. It is zero when
a node contains only one class and larger when classes are mixed. A tree prefers
splits that create purer child nodes.

### Why do decision trees overfit, and how can you control it?
An unrestricted tree can keep making splits that fit noise in the training
data. Limit complexity with settings such as maximum depth, minimum samples per
leaf, or pruning, and select settings using validation data or cross-validation.

### Do decision trees require feature scaling?
Usually not. A tree splits on feature thresholds, so changing a feature's
linear scale generally does not change the possible ordering of its values.
Scale-sensitive models such as logistic regression often do benefit from
scaling.

## 4. Random Forests

### How does a random forest differ from one decision tree?
A random forest combines many trees trained on bootstrap samples. At each split,
each tree considers a random subset of features. Averaging predictions for
regression or voting for classification reduces the variance of an individual
tree and helps decorrelate the trees.

### What is bagging?
Bagging (bootstrap aggregating) trains models on samples drawn with replacement
from the training set, then aggregates their predictions. It is especially
useful for reducing the variance of unstable learners such as deep decision
trees.

### What is an out-of-bag (OOB) score?
Each bootstrap sample leaves out some training observations. A tree can predict
the observations it did not train on; aggregating those predictions across
trees gives an OOB estimate of generalization performance without a separate
validation split.

### Are random-forest feature importances causal explanations?
No. They indicate how features contributed to the fitted forest under a
particular importance measure, not whether a feature causes the outcome.
Correlated features can share or distort importance, so use care when
interpreting or comparing scores.

## 5. Gradient Boosting

### How does gradient boosting work?
It builds weak learners sequentially. Each new learner is trained to improve
the current ensemble, often by fitting residuals or, more generally, the
negative gradient of the loss. The ensemble adds each learner's contribution
to refine predictions.

### How is gradient boosting different from a random forest?
A random forest trains trees largely independently and averages them;
gradient boosting adds trees sequentially, with each stage correcting errors
made by the current ensemble. Boosting can fit complex patterns but needs
careful regularization to avoid overfitting.

### What is the learning rate?
The learning rate scales each new tree's contribution. A smaller rate makes
each update more conservative and often requires more trees; the rate and
number of estimators should be tuned together.

### How does early stopping help?
Early stopping monitors performance on validation data and stops adding trees
when validation performance no longer improves. It helps select ensemble size
and limits overfitting, provided the validation data is kept separate from the
final test set.

## 6. Learning to Rank

### How is ranking different from classification?
Ranking orders items relative to one another, usually within a query or
request. A ranking system may need the most relevant result at the top even
when its exact relevance score is not perfectly calibrated.

### What is NDCG?
Normalized Discounted Cumulative Gain (NDCG) rewards ranking relevant items
highly and discounts items at lower positions. It is normalized against an
ideal ordering, making scores comparable across queries with different
relevance patterns.

### Compare pointwise and pairwise ranking.
A pointwise method predicts a relevance score or label for each
query-item pair, then sorts by score. A pairwise method learns which of two
items should rank higher. Pairwise training directly represents ordering
preferences; either approach must keep query groups correctly defined.

### Why does position matter in a ranking metric?
Users are more likely to see or click items near the top. Metrics such as NDCG
therefore discount relevance at lower ranks, reflecting that placing a relevant
item first is more valuable than placing it much farther down.

## 7. Clustering

### What is clustering, and how is it different from classification?
Clustering is an unsupervised task that groups observations based on
similarity, without provided class labels. Classification learns to predict
known labels from labeled examples.

### How does K-Means work, and what are its limitations?
K-Means alternates between assigning points to their nearest centroid and
updating each centroid to the mean of its assigned points. You must choose `k`;
the method can be sensitive to initialization, feature scale, and outliers, and
often struggles with non-spherical clusters or clusters of different density.

### How can you choose the number of clusters?
The elbow method looks for diminishing returns in within-cluster sum of
squares as `k` grows. The silhouette score measures how well points fit their
own cluster compared with neighboring clusters. Neither gives a universally
correct `k`, so combine the scores with domain knowledge.

### How does DBSCAN differ from K-Means?
DBSCAN groups points in dense regions and marks sparse points as noise. It does
not require choosing the number of clusters and can find non-spherical shapes,
but its results depend on neighborhood and density parameters and can be
difficult when cluster densities vary substantially.

## 8. Dimensionality Reduction

### What does PCA do?
Principal Component Analysis (PCA) creates orthogonal directions, ordered by
how much variance they explain, and projects the data onto selected directions.
It is a linear transformation useful for compression, visualization, and
preprocessing.

### Why should features often be scaled before PCA?
PCA is based on variance. A feature with a numerically large scale can dominate
the principal components even if it is not more meaningful. Standardizing
features is often appropriate when their units or scales differ, though the
right preprocessing depends on the data.

### How do you decide how many principal components to keep?
Inspect cumulative explained variance and the downstream task. Retaining more
components preserves more variance but reduces dimensionality less; retaining
fewer compresses more but may discard useful information. Explained variance
alone does not guarantee better predictive performance.

### How does t-SNE differ from PCA?
t-SNE is a nonlinear technique mainly used to visualize local neighborhood
structure in a low-dimensional plot. Unlike PCA, it is not a linear projection
and its plot axes and between-cluster distances should not be interpreted as
faithful global geometry or as a general-purpose feature transform.

## 9. Association Rules

### What do support, confidence, and lift mean?
For a rule `A → B`, support is the fraction of transactions containing both
`A` and `B`. Confidence is the fraction of transactions with `A` that also
contain `B`. Lift is confidence divided by the overall frequency of `B`;
lift above 1 indicates a positive association relative to that baseline.

### Why is confidence alone misleading?
If `B` is very common, many transactions containing `A` will also contain `B`
even when `A` provides little useful information. Lift compares the observed
co-occurrence with what would be expected from `B`'s base rate.

### What is the Apriori principle?
If an itemset is frequent, all of its subsets must also be frequent. Apriori
uses this property to prune candidate itemsets whose subsets fail a minimum
support threshold, reducing the search space.

### Does an association rule prove that one item causes another?
No. The metrics describe co-occurrence, not causation. Associations can arise
from confounding, popularity, or other factors; causal claims require an
appropriate experimental or causal-analysis design.

## 10. Anomaly Detection

### What makes anomaly detection different from ordinary classification?
Anomaly detection identifies unusual observations, often when labeled examples
of anomalies are scarce or unavailable. The positive class may be rare, and
"unusual" depends on the data and the operational context.

### How do Z-score and IQR methods flag outliers?
A Z-score measures how many standard deviations a value is from the mean; the
IQR method flags values outside bounds based on the first and third quartiles.
These are simple statistical baselines, but their assumptions and
per-feature behavior can miss multivariate anomalies.

### How does Isolation Forest detect anomalies?
Isolation Forest repeatedly partitions the data with random features and
split points. Anomalies tend to be isolated in fewer splits, so shorter average
path lengths indicate more anomalous observations.

### What does the contamination parameter do?
In methods that use contamination, it estimates the expected fraction of
outliers and helps determine a decision threshold. It is not necessarily a
probability that a particular point is anomalous; assess the threshold against
validation data and the practical costs of false alarms and missed anomalies.

## 11. Neural Networks

### What does a neuron compute, and what is a fully connected layer?
A neuron computes an activation of a weighted sum plus a bias:
`a = activation(w · x + b)`. In a fully connected (dense) layer, every neuron
connects to every output neuron in the next layer. Other architectures can use
sparser or structured connections.

### Why do neural networks need nonlinear activation functions?
Without nonlinear activations, composing linear layers is equivalent to one
linear transformation. Nonlinear functions such as ReLU let stacked layers
represent more complex relationships.

### What happens during the forward pass and backpropagation?
The forward pass applies the network's layers to compute predictions and loss.
Backpropagation uses the chain rule to calculate how each weight and bias
contributed to the loss; an optimizer then updates those parameters to reduce
the loss.

### How do you reduce overfitting in a neural network?
Use a suitable model size, validation-based early stopping, regularization, or
more representative training data. Monitor validation performance rather than
training loss alone; a falling training loss does not guarantee better
generalization.

## Cross-topic review

### Why keep a final test set separate from model selection?
Repeatedly using the test set to choose features, thresholds, or
hyperparameters leaks information from it into the modeling process. Use
training and validation data (or cross-validation) for development, then
evaluate the chosen approach once on an untouched test set.

### When should you scale features?
Scaling is often important for distance- or gradient-based methods, including
K-Means, PCA, logistic regression, and many neural networks. Tree-based models
such as decision trees, random forests, and common boosted trees generally do
not require it.

### How do you choose an evaluation metric?
Start from the task and the cost of different errors. For classification,
consider class balance, thresholds, and whether precision or recall matters
more; for regression, consider outliers and the units of error; for ranking,
evaluate order quality with a ranking metric such as NDCG. Always evaluate on
data representative of how the model will be used.
