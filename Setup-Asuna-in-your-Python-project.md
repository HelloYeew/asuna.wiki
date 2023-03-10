We have prepared the GitHub Action workflow that you can use to setup Asuna in your Python project.

This workflow will run test and upload coverage result to Asuna.

## Supported coverage tool

- [Coverage.py](https://github.com/HelloYeew/asuna-coveragepy-action)

## Workflow example

```yaml
name: Continuous Integration

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read
  pull-requests: write  # Required for commenting the result on pull requests

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python 3.11
        uses: actions/setup-python@v3
        with:
          python-version: "3.11"
      
      # Please install your dependencies here to make sure that all dependencies in your project have been installed
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      - name: Test and upload coverage to Asuna
        # See version number in workflow release page
        # The link to the repository is in 'Supported coverage tool' section
        uses: HelloYeew/asuna-coveragepy-action@v.1.1
        with:
          ASUNA_UPLOAD_KEY: ${{ secrets.ASUNA_UPLOAD_KEY }}  # Add Asuna's upload key to your repository secrets
          COVERAGEPY_COMMAND: coverage run test.py  # Your test and coverage command
```