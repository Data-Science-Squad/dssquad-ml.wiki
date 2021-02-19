This sample `.yml` is a production asset that triggers a GitHub Action to automatically run a production Python script (e.g. `train.py`) whenever a `git push` is made to the main branch. This enables automatic model training and inference in production.

The file must be located in the `.github/workflows/` directory, e.g. `.github/workflows/model_run.yml`.

```
# .github/workflows/model_run.yml

name: Neptune actions

on:
  push:
    branches: [master]

jobs:
  compare-experiments:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.7]
    env:
      NEPTUNE_API_TOKEN: ${{ secrets.NEPTUNE_API_TOKEN }}
      NEPTUNE_PROJECT_NAME: ${{ secrets.NEPTUNE_PROJECT_NAME }}

    steps:
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: ${{ matrix.python-version }}

      - name: Checkout main branch
        uses: actions/checkout@v2
        with:
          ref: master

      - name: Setup main branch environment and run experiment
        id: experiment_main
        run: |
          pip install -r requirements.txt
          export NEPTUNE_EXPERIMENT_TAG_ID=$(uuidgen)
          python train.py
          echo ::set-output name=experiment_tag_id::$NEPTUNE_EXPERIMENT_TAG_ID
```