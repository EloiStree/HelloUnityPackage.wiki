## Branch tag and commit target
In your manifest.json
You can use the #Value to define that you want to use a package at a specific point of the git project state.
Example:
Access the In Development branch:
- `"be.eloistree.quickgitutility","https://github.com/EloiStree/2019_07_21_QuickGitUtility.git#InDevelopment"`
Access the project at specific a commit:
- `"be.eloistree.quickgitutility","https://github.com/EloiStree/2019_07_21_QuickGitUtility.git#3bb0f671489ac1b8b33da1886ecaadfc41cf1fce"`