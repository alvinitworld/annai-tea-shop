  { item: "Ginger Tea", price: 15 },
.gitignore
node_modules/
.env
npm-debug.log
==========
app.test.js

    ----------
    const { test } = require('node:test');
    const assert = require('node:assert');
    const app = require('./app');
    
    test('home page returns 200', async () => {
      const server = app.listen(0);
      const { port } = server.address();
      const res = await fetch(`http://localhost:${port}/`);
      assert.strictEqual(res.status, 200);
      server.close();
    });


================

index.js -> file name
    const app = require('./app');
    const PORT = process.env.PORT || 3000;
    app.listen(PORT, () => console.log(`Running on ${PORT}`));

==============

    mkdir .github/workflows
    code .github/workflows/ci.yml
    ----------

⌨️ Type பண்ணுங்க: ci.yml

    ----------
    name: CI
    
    on:
      push:
        branches: [ main ]
      pull_request:
        branches: [ main ]
    
    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-node@v4
            with:
              node-version: 20
              cache: npm
          - run: npm ci
          - run: npm test

  ======
    git add .
    git commit -m "Add test and CI workflow"
    git push origin main

  =====
  Browser → GitHub repo → Actions tab → “CI” run → 🟡

  =========

  GitHub repo → Settings → Secrets and variables → Actions → New repository secret

=====
      docker:
        needs: test
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: docker/login-action@v3
            with:
              username: ${{ secrets.DOCKERHUB_USERNAME }}
              password: ${{ secrets.DOCKERHUB_TOKEN }}
          - uses: docker/build-push-action@v6
            with:
              context: .
              push: true
              tags: |
                ${{ secrets.DOCKERHUB_USERNAME }}/annai-tea-shop:latest
                ${{ secrets.DOCKERHUB_USERNAME }}/annai-tea-shop:${{ github.sha }}

    ----------
    git add .github/workflows/ci.yml
    git commit -m "Build and push Docker image in CI"
    git push origin main
    ----------

    docker pull alvinselva/annai-tea-shop:latest
    docker run -d -p 8080:3000 alvinselva/annai-tea-shop:latest

timeout-minutes: 1
  -----
  app.test.js
      ----------
      assert.strictEqual(res.status, 404);
    ----------

    ----------
    git commit -am "Break the test on purpose"
    git push origin main
    ----------


    ----------
    git commit -am "Fix the test"
    git push origin main
    ----------

    https://github.com/alvinitworld/annai-tea-shop/actions/workflows/ci.yml/badge.svg