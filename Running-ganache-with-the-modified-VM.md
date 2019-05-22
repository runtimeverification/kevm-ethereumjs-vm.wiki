### **Prerequisites:**
* Node
* npm
* Truffle
* kevm-vm

### **Setup:**
* Clone the required repositories and initialize them:
   1. ganache-cli/ `git@github.com:trufflesuite/ganache-cli.git`
      1. `cd ganache-cli && npm install && cd ../`
   2. ganache-core/ `git@github.com:trufflesuite/ganache-core.git`
      1. `cd ganache-core && npm install && cd ../`
   3. modified ethereumjs-vm `git@github.com:runtimeverification/ethereumjs-vm.git`
      1. `cd ethereumjs-vm && npm install && cd ../`
* Link together the repositories
  ```sh
  $ cd ethereumjs-vm/
  $ npm link
  $ cd ../ganache-core/
  $ npm link ethereumjs-vm
  $ npm link
  $ cd ../ganache-cli/
  $ npm link ganache-core
  ```
* Build the cli executable
```sh
  $ cd ganache-cli
  $ npm build
```
### **Running ganache-cli with the modified VM :**

* Open a terminal and launch the `cli` executable which was built earlier
* Open a second terminal and launch the kevm-vm instance with the **port** `8080` and **address** `127.0.0.1`