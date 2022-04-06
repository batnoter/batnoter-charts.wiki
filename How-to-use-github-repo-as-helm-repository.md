* Create a new repository with `main` branch
* Create an orphan `gh-pages` branch
```
git checkout --orphan gh-pages
rm -rf *
git add .
git commit -m "Initial commit" --allow-empty
git push origin gh-pages
```
* Create a new access token with `repo` scope from [https://github.com/settings/tokens](https://github.com/settings/tokens) and copy the value.
* Go to `<Repo> > Settings > Secrets > Actions` and create new repository secret with name `CR_TOKEN` and value as access token.
* Copy all the contents of [charts-repo-actions-demo](https://github.com/helm/charts-repo-actions-demo) excluding `CODE_OF_CONDUCT.md`, `LICENSE`, `README.md` to the `main` branch of your charts repository.
* Delete the example charts from `charts` directory and add your application charts into the directory.
* Push the changes