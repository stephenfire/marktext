* use node.js version 16, add .nvmrc
* node-gyp depends on python distutils module, install it in virtual enviroment:
  * python3 -m venv .venv
  * source .venv/bin/activate
  * python3 -m pip install setuptools
* yarn install
* yarn release:mac
