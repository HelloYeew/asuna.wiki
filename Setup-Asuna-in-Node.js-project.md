We have prepared the GitHub Action workflow that you can use to setup Asuna in your Node.js project.

This workflow will run test and upload coverage result to Asuna.

## Supported coverage tool

- [Istanbul](https://github.com/HelloYeew/asuna-istanbul-action)

## Setup command in package.json

We recommend to add a command specifically for Asuna in your package.json. Below is the minimum setup that you need to do.

```json
{
    "scripts": {
        "test:asuna": "jest --ci --coverage | tee ./coverage.txt"
    },
    "devDependencies": {
        "jest": "^28.1.0"
    },
    "jest": {
        "collectCoverage": true,
        "coverageReporters": [
          "json-summary",
          "text",
          "html"
        ]
    }
}
```

Note : `tee ./coverage.txt` is required to make the Asuna script can read the coverage result.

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
      - name: Set up Node 18
        uses: actions/setup-node@v2
        with:
          node-version: 18

      # Please install your dependencies here to make sure that all dependencies in your project have been installed
      - name: Install dependencies
        run: |
          npm install
      
      - name: Test and upload coverage to Asuna
        # See version number in workflow release page
        # The link to the repository is in 'Supported coverage tool' section
        uses: HelloYeew/asuna-istanbul-action@v.1.1
        with:
          ASUNA_UPLOAD_KEY: ${{ secrets.ASUNA_UPLOAD_KEY }}
          ISTANBUL_COMMAND: "npm run test:asuna"
```