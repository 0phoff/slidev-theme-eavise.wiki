Slidev presentations are actually static websites.
You can thus host your presentation online, meaning anyone can browse to your presentation and access it.

In this guide we will cover some free options for hosting your presentations.


## Github
You can use [github actions](https://github.com/features/actions) to build your presentation and then host it for free with [github pages](https://pages.github.com/).

In order to use these features, you need to create a file called `.github/workflows/deploy.yml` and enter the following content.
Make sure to replace `<repository-name>` with the name of your repository in the build command.
If you use a **main** branch instead of a **master** branch, you need to change that at the top of the file as well.

```yaml
name: Build and Deploy Presentation
on:
  push:
    branches:
      - master
permissions:
  contents: write
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      # Checkout repository
      - name: Checkout
        uses: actions/checkout@v3

      # Setup Node & pnpm
      - name: Setup PNPM
        uses: pnpm/action-setup@v2
        with:
          version: 8
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: 'latest'
          cache: pnpm

      # Install dependencies
      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      # Build demo
      - name: Build
        run: pnpm run build --base /<repository-name>/
        
      # Deploy
      - name: Deploy
        uses: JamesIves/github-pages-deploy-action@v4
        with:
          folder: dist
```

Whenever you push a new update to your master branch, this action will get started and rebuild your presentation.
You can then access your presentation by browsing to `https://<username>.github.io/<repository-name>/`.

> **NOTE**  
> If you want to provide a downloadable PDF to your audience as well, you can add the `--download` flag to the build command.
> You can also add any of the export options you need (eg. `--per-slide`, `--with-clicks`). 

## Gitlab
TODO