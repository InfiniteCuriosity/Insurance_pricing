# How the NumericEnsembles package beat four Kaggle data science competitions

# Abstract:
The Insurance data set has been used multiple times in data science competitions. The NumericEnsembles package was used to analyze the Insurance data set, and compare the results to the top scores in four separate Kaggle data science competitions. The goal is to find the model with the lowest root mean squared error (RMSE) when measuring charges in the Insurance data set. The model with the lowest RMSE returned by the NumericEnsembles package had an RMSE of 84.2009 (95% CI: 77.0765, 91.3253), and a total of 16 models from the NumericEnsembles package had a lower RMSE than the winning score in the four Kaggle competitions (4725.21766, 2167.23276, 4774.06854, and 4217.16664). The reasons the NumericEnsembles package had a lower score than the best score in four Kaggle competitions will be discussed.

The NumericEnsembles package also tests for overfitting, and the model with the lowest RMSE had an overfitting value of 1.108 and a standard deviation of 0.0813.

# Introduction
The issue with the Insurance data set is to accurately predict expenses, given the data.

Many organizations face similar issues every single day. They want to predict losses, so they want to predict the loss with the highest degree of accuracy. The more accurate the prediction, the more money is saved and the better they can help their customers. An optimal solution here can help a company save money and time, and provide better service to its customers. On the other hand, a poor quality result will cost money, and possibly customers.

# Literature review/summary, history of previous results
The Insurance data set first appears in the book, Machine Learning with R, by Brian Lantz. The original data may be found here: https://github.com/PacktPublishing/Machine-Learning-with-R-Third-Edition/blob/master/Chapter06/insurance.csv

The data has been used many times and we will see how our results using NumericEnsembles compare to the results from four Kaggle competitions.

# Exploratory Data Analysis

1.  Head of the data. The first five rows of the data are:

## A. Head of the data

The first five rows of the original data set are:

| 1   | age | sex    | bmi  | children | smoker | region    | expenses |
|-----|-----|--------|------|----------|--------|-----------|----------|
| 2   | 19  | female | 27.9 | 0        | yes    | southwest | 16884.92 |
| 3   | 18  | male   | 33.8 | 1        | no     | southeast | 1725.55  |
| 4   | 28  | male   | 33.0 | 3        | no     | southeast | 4449.46  |
| 5   | 33  | male   | 22.7 | 0        | no     | northwest | 21984.47 |
| 6   | 32  | male   | 28.9 | 0        | no     | northwest | 3866.86  |

We can see the data has eight columns: Row number, age, sex, bmi (body mass index), smoker (yes or no), region, and expenses.

The NumericEnsembles package has features to optimize the data set. One of the features allows the user to optimize the columns that are used in the analysis. The method used in this analysis is BIC Forward. This results in the following four columns being used in the analysis: Age, bmi, children and expenses. All rows are kept in the analysis.

## B. Data summary

|        | age    | bmi     | children | expenses   |
|--------|--------|---------|----------|------------|
| Min.   | 18     | 15.96   | 0        | 1121.8739  |
| 1st Qu | 27     | 26.2963 | 0        | 4740.2872  |
| Median | 39     | 30.4    | 1        | 9382.033   |
| Mean   | 39.207 | 30.6634 | 1.0949   | 13270.4223 |
| 3rd Qu | 51     | 34.6938 | 2        | 16639.9125 |
| Max.   | 64     | 53.13   | 5        | 63770.428  |

: Data summary of the Insurance data set

It is notable that the mean and median bmi in the data set are both above 30, but the median and mean expenses differ by several thousand dollars.

## C. Correlation of the original Insurance data

This:

![Correlation of the data as circles and colors](https://github.com/InfiniteCuriosity/Insurance_pricing/blob/images/Correlation_plot_of_the_numeric_data.png)

As the plot above shows, all of the features are correlated at a value of 0.30 or less, so there is no strong correlation in the original data set.

## D. Histograms of each numeric column:

![Histograms of the numeric columns](https://github.com/InfiniteCuriosity/Insurance_pricing/blob/images/histograms.png)

The plot (above) shows histograms for age, bmi, children, and y (the charges), as follows: a. There are more people age 18 and 19 in the sample than any other individual age group. b. The number of people is approximately equal from age 20 to 55, at which point the number falls off and never goes back up. c. The histogram for bmi is roughly normally distributed, with the majority falling between 25 to 35. However, there are still a number of people in the data set with bmi values over 40. d. The histogram for children shows the most common value is 0 children, and the most with five children. e. The histogram for charges shows the largest cluster is below 20,000, but there are many charges between 20,000 and 40,000, with other charges over 50,000.

## E. y (predictor variable) vs each target variable (charges)

![Each predictor vs target](https://github.com/InfiniteCuriosity/Insurance_pricing/blob/images/predictor_vs_target.png)

The graph shows three plots, as follows: a. Age. Charges (y-axis) go up as age (x-axis) goes up. b. BMI. Charges (y-axis) are highest for people with BMI above 30 (x-axis). c. Children. The charges (y-axis) go down as the number of children (x-axis) goes up. However, two of the highest charges are for people with 0 children.

## F. Boxplots of the numeric data![Boxplots of the numeric columns](https://github.com/InfiniteCuriosity/Insurance_pricing/blob/images/boxplots.png)

The box plots of the data show age and number of children do not have outliers, but bmi and charges have values outside of the box (Q1 to Q3). We will look at what most strongly predicts those charges in section five of this report.

## G. Outlier analysis

![Outlier plot](https://github.com/InfiniteCuriosity/Insurance_pricing/blob/images/cooks_distance_plot.png)

There is no immediate pattern regarding age or sex, but all the bmi values are above 30.0, and all are smokers. This leads to the question about the highest charges. Here are the 25 highest charges in the Insurance data set, in descending order of charges:

| age |   sex  |  bmi   |children| smoker |   region  | charges |
|-----|--------|--------|--------|--------|-----------|---------|
|  54 | female | 47.410 |   0    | yes    | southeast | 63770.43|
|  45 | male   | 30.360 |   0    | yes    | southeast | 62592.87|
|  52 | male   | 34.485 |   3    | yes    | northwest | 60021.40|
|  31 | female | 38.095 |   1    | yes    | northeast | 58571.07|
|  33 | female | 35.530 |   0    | yes    | northwest | 55135.40|
|  60 | male   | 32.800 |   0    | yes    | southwest | 52590.83|
|  28 | male   | 36.400 |   1    | yes    | southwest | 51194.56|
|  64 | male   | 36.960 |   2    | yes    | southeast | 49577.66|
|  59 | male   | 41.140 |   1    | yes    | southeast | 48970.25|
|  44 | female | 38.060 |   0    | yes    | southeast | 48885.14|
|  63 | female | 37.700 |   0    | yes    | southwest | 48824.45|
|  57 | male   | 42.130 |   1    | yes    | southeast | 48675.52|
|  60 | male   | 40.920 |   0    | yes    | southeast | 48673.56|
|  54 | male   | 40.565 |   3    | yes    | northeast | 48549.18|
|  61 | female | 36.385 |   1    | yes    | northeast | 48517.56|
|  60 | male   | 39.900 |   0    | yes    | southwest | 48173.36|
|  64 | female | 33.800 |   1    | yes    | southwest | 47928.03|
|  59 | female | 36.765 |   1    | yes    | northeast | 47896.79|
|  58 | male   | 36.955 |   2    | yes    | northwest | 47496.49|
|  51 | male   | 42.900 |   2    | yes    | southeast | 47462.89|
|  61 | male   | 36.300 |   1    | yes    | southwest | 47403.88|
|  63 | female | 32.200 |   2    | yes    | southwest | 47305.31|
|  64 | female | 31.300 |   2    | yes    | southwest | 47291.06|
|  52 | male   | 41.800 |   2    | yes    | southeast | 47269.85|
|  63 | male   | 35.090 |   0    | yes    | southeast | 47055.53|





From this it can be clearly seen that all 25 individuals are smokers, and have a bmi over 30.0.

# 4. Four separate Kaggle Competition results as a baseline

| Competition name | Link | Winning name | Best team RMSE (lower score is better) | Entries |
|---------------|---------------|---------------|---------------|---------------|
| KMIT-Competition-Regression-I-Insurance | <https://www.kaggle.com/competitions/kmit-competition-regression-i-insurance/leaderboard> | AKASH_MURIKI | 4725.21766 | 5 |
| ABES Machine Learning Challenge | <https://www.kaggle.com/competitions/abes-data-science-challenge-2025/leaderboard> | Himanshu Kapoor | 2167.23276 | 5 |
| DataC'EPT : Insurance charges prediction | <https://www.kaggle.com/competitions/datacept-insurance-charges-prediction/leaderboard> | Sofien RESIFI | 4774.06854 | 20 |
| Examen Machine Learning and Data Viz-22-23 A4 EVD | <https://www.kaggle.com/competitions/examen-machine-learning-and-data-viz-22-23-a4-evd/leaderboard> | Gaspard Robbe | 4217.16664 | 16 |

We will use the results of these four competitions on the Insurance data set to compare the results we get using the NumericEnsembles package.

<div class="row"><div class="col-md-12"><div class="panel panel-success"><div class="panel-heading "><h3 class="panel-title">HTML Table Preview</h3></div>
<table border=1 class="table table-striped table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">age</th>
<th title="Field #2">sex</th>
<th title="Field #3">bmi</th>
<th title="Field #4">children</th>
<th title="Field #5">smoker</th>
<th title="Field #6">region</th>
<th title="Field #7">charges</th>
</tr></thead>
<tbody><tr><td align="right">54</td>
<td>female</td>
<td align="right">47.410</td>
<td align="right">0</td>
<td>yes</td>
<td>southeast</td>
<td align="right">63770.42801</td>
</tr>
<tr><td align="right">45</td>
<td>male</td>
<td align="right">30.360</td>
<td align="right">0</td>
<td>yes</td>
<td>southeast</td>
<td align="right">62592.87309</td>
</tr>
<tr><td align="right">52</td>
<td>male</td>
<td align="right">34.485</td>
<td align="right">3</td>
<td>yes</td>
<td>northwest</td>
<td align="right">60021.39897</td>
</tr>
<tr><td align="right">31</td>
<td>female</td>
<td align="right">38.095</td>
<td align="right">1</td>
<td>yes</td>
<td>northeast</td>
<td align="right">58571.07448</td>
</tr>
<tr><td align="right">33</td>
<td>female</td>
<td align="right">35.530</td>
<td align="right">0</td>
<td>yes</td>
<td>northwest</td>
<td align="right">55135.40209</td>
</tr>
<tr><td align="right">60</td>
<td>male</td>
<td align="right">32.800</td>
<td align="right">0</td>
<td>yes</td>
<td>southwest</td>
<td align="right">52590.82939</td>
</tr>
<tr><td align="right">28</td>
<td>male</td>
<td align="right">36.400</td>
<td align="right">1</td>
<td>yes</td>
<td>southwest</td>
<td align="right">51194.55914</td>
</tr>
<tr><td align="right">64</td>
<td>male</td>
<td align="right">36.960</td>
<td align="right">2</td>
<td>yes</td>
<td>southeast</td>
<td align="right">49577.66240</td>
</tr>
<tr><td align="right">59</td>
<td>male</td>
<td align="right">41.140</td>
<td align="right">1</td>
<td>yes</td>
<td>southeast</td>
<td align="right">48970.24760</td>
</tr>
<tr><td align="right">44</td>
<td>female</td>
<td align="right">38.060</td>
<td align="right">0</td>
<td>yes</td>
<td>southeast</td>
<td align="right">48885.13561</td>
</tr>
<tr><td align="right">63</td>
<td>female</td>
<td align="right">37.700</td>
<td align="right">0</td>
<td>yes</td>
<td>southwest</td>
<td align="right">48824.45000</td>
</tr>
<tr><td align="right">57</td>
<td>male</td>
<td align="right">42.130</td>
<td align="right">1</td>
<td>yes</td>
<td>southeast</td>
<td align="right">48675.51770</td>
</tr>
<tr><td align="right">60</td>
<td>male</td>
<td align="right">40.920</td>
<td align="right">0</td>
<td>yes</td>
<td>southeast</td>
<td align="right">48673.55880</td>
</tr>
<tr><td align="right">54</td>
<td>male</td>
<td align="right">40.565</td>
<td align="right">3</td>
<td>yes</td>
<td>northeast</td>
<td align="right">48549.17835</td>
</tr>
<tr><td align="right">61</td>
<td>female</td>
<td align="right">36.385</td>
<td align="right">1</td>
<td>yes</td>
<td>northeast</td>
<td align="right">48517.56315</td>
</tr>
<tr><td align="right">60</td>
<td>male</td>
<td align="right">39.900</td>
<td align="right">0</td>
<td>yes</td>
<td>southwest</td>
<td align="right">48173.36100</td>
</tr>
<tr><td align="right">64</td>
<td>female</td>
<td align="right">33.800</td>
<td align="right">1</td>
<td>yes</td>
<td>southwest</td>
<td align="right">47928.03000</td>
</tr>
<tr><td align="right">59</td>
<td>female</td>
<td align="right">36.765</td>
<td align="right">1</td>
<td>yes</td>
<td>northeast</td>
<td align="right">47896.79135</td>
</tr>
<tr><td align="right">58</td>
<td>male</td>
<td align="right">36.955</td>
<td align="right">2</td>
<td>yes</td>
<td>northwest</td>
<td align="right">47496.49445</td>
</tr>
<tr><td align="right">51</td>
<td>male</td>
<td align="right">42.900</td>
<td align="right">2</td>
<td>yes</td>
<td>southeast</td>
<td align="right">47462.89400</td>
</tr>
<tr><td align="right">61</td>
<td>male</td>
<td align="right">36.300</td>
<td align="right">1</td>
<td>yes</td>
<td>southwest</td>
<td align="right">47403.88000</td>
</tr>
<tr><td align="right">63</td>
<td>female</td>
<td align="right">32.200</td>
<td align="right">2</td>
<td>yes</td>
<td>southwest</td>
<td align="right">47305.30500</td>
</tr>
<tr><td align="right">64</td>
<td>female</td>
<td align="right">31.300</td>
<td align="right">2</td>
<td>yes</td>
<td>southwest</td>
<td align="right">47291.05500</td>
</tr>
<tr><td align="right">52</td>
<td>male</td>
<td align="right">41.800</td>
<td align="right">2</td>
<td>yes</td>
<td>southeast</td>
<td align="right">47269.85400</td>
</tr>
<tr><td align="right">63</td>
<td>male</td>
<td align="right">35.090</td>
<td align="right">0</td>
<td>yes</td>
<td>southeast</td>
<td align="right">47055.53210</td>
</tr>
</tbody></table>
</div></div></div>




# Model building

### Function call (replace with your function call):

```         
library(NumericEnsembles)
Numeric(data = MASS::Boston,
        colnum = 14,
        numresamples = 25,
        remove_VIF_above = 5.00,
        remove_data_correlations_greater_thank = 0.99,
        remove_ensemble_correlations_greater_than = 1.00,
        scale_all_predictors_in_data = "N",
        data_reduction_method = 1,
        ensemble_reduction_method = 0,
        how_to_handle_strings = 0,
        predict_on_new_data = "N",
        save_all_trained_models = "N",
        set_seed = "N",
        save_all_plots = "N",
        use_parallel = "Y",
        train_amount = 0.60,
        test_amount = 0.20,
        validation_amount = 0.20)
```

Discussion of function call here. (For example, the code above randomly
resamples the data 25 times, saves all trained models and plots, and
uses data reduction method = 1, and sets train = 0.60, test = 0.20,
validation = 0.20, you might want to discuss other aspects of the
function call. For example, the function call does not set a seed, so
the results are random.)

### **List of models (individual models first):**

**Bagging:**

`bagging_train_fit <- ipred::bagging(formula = y ~ ., data = train)`

**BayesGLM:**

`bayesglm_train_fit <- arm::bayesglm(y ~ ., data = train, family = gaussian(link = "identity"))`

**BayesRNN**:

`bayesrnn_train_fit <- brnn::brnn(x = as.matrix(train), y = trai$y)`

**Cubist:**

`cubist_train_fit <- Cubist::cubist(x = train[, 1:ncol(train) - 1], y = train$y)`

**Earth:**

`earth_train_fit <- earth::earth(x = train[, 1:ncol(train) - 1], y = train$y)`

**Elastic (optimized by cross-validation):**

```         
y <- train$y
x <- data.matrix(train %>% dplyr::select(-y))
elastic_model <- glmnet::glmnet(x, y, alpha = 0.5)
elastic_cv <- glmnet::cv.glmnet(x, y, alpha = 0.5)
best_elastic_lambda <- elastic_cv$lambda.min
best_elastic_model <- glmnet::glmnet(x, y, alpha = 0, lambda = best_elastic_lambda)
```

**Generalized Additive Models (with smoothing splines):**

```         
n_unique_vals <- purrr::map_dbl(df, dplyr::n_distinct)

# Names of columns with >= 4 unique vals
keep <- names(n_unique_vals)[n_unique_vals >= 4]

gam_data <- df %>%
dplyr::select(dplyr::all_of(keep))

# Model data
train1 <- train %>%
dplyr::select(dplyr::all_of(keep))

test1 <- test %>%
dplyr::select(dplyr::all_of(keep))

validation1 <- validation %>%
dplyr::select(dplyr::all_of(keep))

names_df <- names(gam_data[, 1:ncol(gam_data) - 1])
f2 <- stats::as.formula(paste0("y ~", paste0("gam::s(", names_df, ")", collapse = "+")))

gam_train_fit <- gam(f2, data = train1)
```

**Gradient Boosted:**

```         
gb_train_fit <- gbm::gbm(train$y ~ ., data = train, distribution = "gaussian", n.trees = 100, shrinkage = 0.1, interaction.depth = 10)
```

**Lasso:**

```         
y <- train$y
x <- data.matrix(train %>% dplyr::select(-y))
lasso_model <- glmnet(x, y, alpha = 1)
lasso_cv <- glmnet::cv.glmnet(x, y, alpha = 1)
best_lasso_lambda <- lasso_cv$lambda.min
best_lasso_model <- glmnet(x, y, alpha = 1, lambda = best_lasso_lambda)
```

**Linear (optimized by tuning):**

```         
linear_train_fit <- e1071::tune.rpart(formula = y ~ ., data = train)
```

**Neuralnet:**

```         
neuralnet_train_fit <- nnet::nnet(train$y ~ ., data = train, size = 0, linout = TRUE, skip = TRUE)
```

**Partial Least Squares:**

```         
pls_train_fit <- pls::plsr(train$y ~ ., data = train)
```

**Principal Components:**

```         
pcr_train_fit <- pls::pcr(train$y ~ ., data = train)
```

**Ridge (optimized via cross-validation):**

```         
y <- train$y
x <- data.matrix(train %>% dplyr::select(-y))
ridge_model <- glmnet(x, y, alpha = 0)
ridge_cv <- glmnet::cv.glmnet(x, y, alpha = 0)
best_ridge_lambda <- ridge_cv$lambda.min
best_ridge_model <- glmnet(x, y, alpha = 0, lambda = best_ridge_lambda)
```

**Rpart:**

```         
rpart_train_fit <- rpart::rpart(train$y ~ ., data = train)
```

**Support Vector Machines (optimized by tuning):**

```         
svm_train_fit <- e1071::tune.svm(x = train, y = train$y, data = train)
```

**Trees:**

```         
tree_train_fit <- tree::tree(train$y ~ ., data = train)
```

**XGBoost (Extreme Gradient Boosting):**

```         
train_x <- data.matrix(train[, -ncol(train)])
train_y <- train[, ncol(train)]

# define predictor and response variables in test set
test_x <- data.matrix(test[, -ncol(test)])
test_y <- test[, ncol(test)]

# define predictor and response variables in validation set
validation_x <- data.matrix(validation[, -ncol(validation)])
validation_y <- validation[, ncol(validation)]

# define final train, test and validation sets
xgb_train <- xgboost::xgb.DMatrix(data = train_x, label = train_y)
xgb_test <- xgboost::xgb.DMatrix(data = test_x, label = test_y)
xgb_validation <- xgboost::xgb.DMatrix(data = validation_x, label = validation_y)

# define watchlist
watchlist <- list(train = xgb_train, validation = xgb_validation)
watchlist_test <- list(train = xgb_train, test = xgb_test)
watchlist_validation <- list(train = xgb_train, validation = xgb_validation)

# fit XGBoost model and display training and validation data at each round
xgb_model <- xgboost::xgb.train(data = xgb_train, max.depth = 3, watchlist = watchlist_test, nrounds = 70)
```

**How the ensemble is made:**

```         
 ensemble <- data.frame(
      "Bagging" = y_hat_bagging * 1 / bagging_holdout_RMSE_mean,
      "BayesGLM" = y_hat_bayesglm * 1 / bayesglm_holdout_RMSE_mean,
      "BayesRNN" = y_hat_bayesrnn * 1 / bayesrnn_holdout_RMSE_mean,
      "Cubist" = y_hat_cubist * 1 / cubist_holdout_RMSE_mean,
      "Earth" = y_hat_earth * 1 / earth_holdout_RMSE_mean,
      "Elastic" = y_hat_elastic *1 / elastic_holdout_RMSE,
      "GAM" = y_hat_gam * 1 / gam_holdout_RMSE_mean,
      "GBM" = y_hat_gb * 1 / gb_holdout_RMSE_mean,
      "Lasso" = y_hat_lasso *1 / lasso_holdout_RMSE_mean,
      "Linear" = y_hat_linear * 1 / linear_holdout_RMSE_mean,
      "Neuralnet" = y_hat_neuralnet *1 / neuralnet_holdout_RMSE_mean,
      "PCR" = y_hat_pcr * 1 / pcr_holdout_RMSE_mean,
      "PLS" = y_hat_pls * 1 / pls_holdout_RMSE_mean,
      "Ridge" = y_hat_ridge *1 / ridge_holdout_RMSE_mean,
      "Rpart" = y_hat_rpart * 1 / rpart_holdout_RMSE_mean,
      "SVM" = y_hat_svm * 1 / svm_holdout_RMSE_mean,
      "Tree" = y_hat_tree * 1 / tree_holdout_RMSE_mean,
      "XGBoost" = y_hat_xgb * 1 / xgb_holdout_RMSE_mean
    )

ensemble$y_ensemble <- c(test$y, validation$y)
y_ensemble <- c(test$y, validation$y)

if(sum(is.na(ensemble > 0))){
ensemble <- ensemble[stats::complete.cases(ensemble), ] # Removes rows with NAs
    }

ensemble <- Filter(function(x) stats::var(x) != 0, ensemble) # Removes columns with no variation
```

**Ensemble Bagging:**

```         
ensemble_bagging_train_fit <- ipred::bagging(formula = y_ensemble ~ ., data = ensemble_train)
```

**Ensemble BayesGLM:**

```         
ensemble_bayesglm_train_fit <- arm::bayesglm(y_ensemble ~ ., data = ensemble_train, family = gaussian(link = "identity"))
```

**Ensemble BayesRNN:**

```         
ensemble_bayesrnn_train_fit <- brnn::brnn(x = as.matrix(ensemble_train), y = ensemble_train$y_ensemble)
```

**Ensemble Cubist:**

```         
ensemble_cubist_train_fit <- Cubist::cubist(x = ensemble_train[, 1:ncol(ensemble_train) - 1], y = ensemble_train$y_ensemble)
```

**Ensemble Earth:**

```         
ensemble_earth_train_fit <- earth::earth(x = ensemble_train[, 1:ncol(ensemble_train) - 1], y = ensemble_train$y_ensemble)
```

**Ensemble Elastic (optimized by cross-validation):**

```         
ensemble_y <- ensemble_train$y_ensemble
ensemble_x <- data.matrix(ensemble_train %>% dplyr::select(-y_ensemble))
ensemble_elastic_model <- glmnet(ensemble_x, ensemble_y, alpha = 0.5)
ensemble_elastic_cv <- glmnet::cv.glmnet(ensemble_x, ensemble_y, alpha = 0.5)
ensemble_best_elastic_lambda <- ensemble_elastic_cv$lambda.min
ensemble_best_elastic_model <- glmnet(ensemble_x, ensemble_y, alpha = 0, lambda = ensemble_best_elastic_lambda)
```

**Ensemble Gradient Boosted:**

```         
ensemble_gb_train_fit <- gbm::gbm(ensemble_train$y_ensemble ~ .,
data = ensemble_train, distribution = "gaussian", n.trees = 100,
shrinkage = 0.1, interaction.depth = 10
      )
```

**Ensemble Lasso:**

```         
ensemble_y <- ensemble_train$y_ensemble
ensemble_x <- data.matrix(ensemble_train %>% dplyr::select(-y_ensemble))
ensemble_lasso_model <- glmnet(ensemble_x, ensemble_y, alpha = 1)
ensemble_lasso_cv <- glmnet::cv.glmnet(ensemble_x, ensemble_y, alpha = 1)
ensemble_best_lasso_lambda <- ensemble_lasso_cv$lambda.min
ensemble_best_lasso_model <- glmnet(ensemble_x, ensemble_y, alpha = 1, lambda = ensemble_best_lasso_lambda)
```

**Ensemble Linear (optimized by tuning):**

```         
ensemble_linear_train_fit <- e1071::tune.rpart(formula = y_ensemble ~ ., data = ensemble_train)
```

**Ensemble Ridge:**

```         
ensemble_y <- ensemble_train$y_ensemble
ensemble_x <- data.matrix(ensemble_train %>% dplyr::select(-y_ensemble))
ensemble_ridge_model <- glmnet(ensemble_x, ensemble_y, alpha = 0)
ensemble_ridge_cv <- glmnet::cv.glmnet(ensemble_x, ensemble_y, alpha = 0)
ensemble_best_ridge_lambda <- ensemble_ridge_cv$lambda.min
ensemble_best_ridge_model <- glmnet(ensemble_x, ensemble_y, alpha = 0, lambda = ensemble_best_ridge_lambda)
```

**Ensemble RPart:**

```         
ensemble_rpart_train_fit <- rpart::rpart(ensemble_train$y_ensemble ~ ., data = ensemble_train)
```

**Ensemble Support Vector Machines (optimized by tuning):**

```         
ensemble_svm_train_fit <- e1071::tune.svm(x = ensemble_train, y = ensemble_train$y_ensemble, data = ensemble_train)
```

**Ensemble Trees:**

```         
ensemble_tree_train_fit <- tree::tree(ensemble_train$y_ensemble ~ ., data = ensemble_train)
```

**Ensemble XGBoost (Extreme Gradient Boosting):**

```         
ensemble_train_x <- data.matrix(ensemble_train[, -ncol(ensemble_train)])
ensemble_train_y <- ensemble_train[, ncol(ensemble_train)]

# define predictor and response variables in test set
ensemble_test_x <- data.matrix(ensemble_test[, -ncol(ensemble_test)])
ensemble_test_y <- ensemble_test[, ncol(ensemble_test)]

# define predictor and response variables in validation set
ensemble_validation_x <- data.matrix(ensemble_validation[, -ncol(ensemble_validation)])
ensemble_validation_y <- ensemble_validation[, ncol(ensemble_validation)]

# define final train, test and validationing sets
ensemble_xgb_train <- xgboost::xgb.DMatrix(data = ensemble_train_x, label = ensemble_train_y)
ensemble_xgb_test <- xgboost::xgb.DMatrix(data = ensemble_test_x, label = ensemble_test_y)
ensemble_xgb_validation <- xgboost::xgb.DMatrix(data = ensemble_validation_x, label = ensemble_validation_y)

# define watchlist
ensemble_watchlist <- list(train = ensemble_xgb_train, validation = ensemble_xgb_validation)
ensemble_watchlist_test <- list(train = ensemble_xgb_train, test = ensemble_xgb_test)
ensemble_watchlist_validation <- list(train = ensemble_xgb_train, validation = ensemble_xgb_validation)

# fit XGBoost model and display training and validation data at each round

ensemble_xgb_model <- xgboost::xgb.train(data = ensemble_xgb_train, max.depth = 3, watchlist = ensemble_watchlist_test, nrounds = 70)
ensemble_xgb_model_validation <- xgboost::xgb.train(data = ensemble_xgb_train, max.depth = 3, watchlist = ensemble_watchlist_validation, nrounds = 70)
```

# Model evaluations

1.  Accuracy and standard deviation of the root mean squared error of
    all models (put model accuracy barchart here)

2.  Accuracy (choose fixed or free scales) by resample and model here

3.  Mean bias barchart

4.  Bias plot

5.  Duration barchart

6.  Head of the ensemble (report)

7.  Overfitting (Holdout RMSE / Train RMSE) barchart (measures
    reproducibility)

8.  Overfitting (Holdout RMSE / Train RMSE) by model and resample
    (choose fixed or free scales)

9.  Kolomogorov-Smirnov test barchart

10. t-test bar chart

11. Train vs holdout by model and resample (choose fixed or free scales)

12. Summary report

13. Ensemble Correlation report

14. Head of ensemble report

# Final model selection

Most accurate model:

1.  Mean holdout RMSE

2.  Standard deviation of mean RMSE

3.  t-test value (mean)

4.  t-test standard deviation

5.  KS-Test (mean)

6.  KS-Test (standard deviation)

7.  Bias

8.  Bias standard deviation

9.  Train RMSE

10. Test RMSE

11. Validation RMSE

12. Holdout vs train RMSE

13. Holdout vs train standard deviation

14. Duration (mean)

15. The actual model

16. Meta-data about the most accurate model

**Most accurate model charts:**

1.  Predicted vs actual chart

2.  Residuals chart

3.  Histogram of residuals

4.  Q-Q chart

# Optional: Predict on untrained data results

# Optional: Fully reproducible example using these trained models

# Strongest predictive features

# Strongest predictors of the predictors

# Strongest evidence based recommendations with margins of error(s)

# Comparison of current results vs previous results

# Future goals with this data set

# References
