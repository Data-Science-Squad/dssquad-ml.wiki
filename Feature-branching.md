To keep the main branch clean, commits should be pushed to feature branches. "Features" for machine learning development are different than other software products. You might think of features as simply your personal development branch. 

An example workflow to create your personal development branch and commit files:

*Note: clone the repository first if not already*

```
git checkout main
git pull origin main
git checkout -b firstname_lastname_dev

# do work, e.g. EDA.ipynb

git add --all
git commit -m "adding EDA.ipynb"
git push origin firstname_lastname_dev
```

Once the ML model is finalized and ready for production, a team member should create another branch that includes the production scripts.
Once you've developed a feature that needs to pushed into production (e.g. production script for retraining the model), push the new feature branch using the following:

```
git checkout main
git pull origin main
git checkout -b prod_ml
git add --all
git commit -m "production scripts for training/inferece and Python requirements"
git push origin prod_ml
```

These production assets will need to be merged into the main branch via a Pull Request. The Pull Request will be reviewed by an administrator prior to acceptance into the main branch. To submit a Pull Request to merge production code into the main branch, sign in to the GitHub repo and follow the steps to submit a Pull Request.
