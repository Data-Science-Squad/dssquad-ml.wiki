[neptune.ai](https://neptune.ai/) is a service for logging and tracking performance metrics associated with machine learning models. Neptune can be used during development to track experiments and compare models, and it can be used in production to monitor model performance with each new run.

The following code snippets demonstrates the basic usage of neptune.ai.

### Prerequisites

Set the following environment variables to log model metrics in the Dev and Prod workspaces in Neptune. Contact Danny to obtain the official Neptune project API token.

```
import os
os.environ["NEPTUNE_API_TOKEN"] = ""
os.environ["NEPTUNE_PROJECT_DEV"] = "dannymorris/DS-Squad-Dev"
os.environ["NEPTUNE_PROJECT_PROD"] = "dannymorris/DS-Squad-Prod"
```

### Example: Logging metrics in development

```
# Libraries
import neptune
from sklearn.metrics import accuracy_score

# Model hyperparameters
LGBM_PARAMS = {
          'boosting_type': 'gbdt',
          'objective': 'multiclass',
          'num_class': 3,
          'num_leaves': 27,
          'learning_rate': 0.01,
          'feature_fraction': 0.2,
          'seed': 1234
          }

# train() ...
# test() ...

# Initialize Neptune
neptune.init(api_token=os.getenv('NEPTUNE_API_TOKEN'),
             project_qualified_name=os.getenv('NEPTUNE_PROJECT_DEV'))

# Create an experiment and log hyperparameters
neptune.create_experiment('DannyMorris-Test-LGBM', params={**LGBM_PARAMS})

# Log accuracy
accuracy = accuracy_score(y_test, y_test_pred.argmax(axis=1))
neptune.log_metric('accuracy', accuracy)
```

### Example: Logging metrics in production

```
# Libraries
import neptune
from sklearn.metrics import accuracy_score

LGBM_PARAMS = {
          'boosting_type': 'gbdt',
          'objective': 'multiclass',
          'num_class': 3,
          'num_leaves': 10,
          'learning_rate': 0.01,
          'feature_fraction': 0.8,
          'seed': 1234
          }

# train() ...

# Initialize Neptune
neptune.init(api_token=os.getenv('NEPTUNE_API_TOKEN'),
             project_qualified_name=os.getenv('NEPTUNE_PROJECT_PROD'))

# Create an experiment and log hyperparameters
neptune.create_experiment('Prod-LGBM', params={**LGBM_PARAMS})

# Log accuracy
accuracy = accuracy_score(y_train, y_train_pred.argmax(axis=1))
neptune.log_metric('accuracy', accuracy)
```