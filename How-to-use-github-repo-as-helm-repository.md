* Create a new repository with `main` branch
* Create an orphan `gh-pages` branch
```
git checkout --orphan gh-pages
rm -rf *
git add .
git commit -m "Initial commit" --allow-empty
git push origin gh-pages
```
* Copy all the contents of [charts-repo-actions-demo](https://github.com/helm/charts-repo-actions-demo) excluding `CODE_OF_CONDUCT.md`, `LICENSE`, `README.md` to the `main` branch of your charts repository.
* Delete the example charts from `charts` directory and add your application charts into the directory.
* Set `sign: false` inside `cr.yaml` to disable GPG signing.
* Push the changes