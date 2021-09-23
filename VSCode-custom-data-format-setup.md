# Preface
Aside from the web components manifest output `[custom-elements.json]`, you can also produce another output specifically for VSCode.
This custom data format provides the ability for autocompletion, type checking (if available) and documentation on hover in HMTL/CSS
files.

# Setup
```sh
npm run build:docs:vscode-schema
```
1. Run to build the manifest file (`vscode-html-custom-data.json`)
2. Inside your VSCode project settings point to the manifest file


![Screenshot 2021-09-08 143953](https://user-images.githubusercontent.com/20106115/132503398-8bd3f7df-7ed0-4481-ad63-81327255caa9.jpg)

3. Test your component and enjoy!

![1](https://user-images.githubusercontent.com/20106115/132504156-6333dd4d-9720-4771-901e-c5c11bbecfd5.jpg)