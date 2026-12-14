name: Installer Node.js

on:
  workflow_dispatch:

jobs:
  node:
    name: Ubuntu ${{ matrix.version_ubuntu }} - Node ${{ matrix.version_node }}
    runs-on: ubuntu-${{ matrix.version_ubuntu }}.04
    strategy:
      matrix:
        version_ubuntu: [22, 24]
        version_node: [18, 20, 22]
    steps:
      - name: Installer Node.js ${{ matrix.version_node }}
        uses: actions/setup-node@v6.1.0
        with:
          node-version: ${{ matrix.version_node }}

      - name: Afficher les versions
        run: |
          echo "Ubuntu : $(lsb_release -ds)"
          echo "Node   : $(node --version)"
