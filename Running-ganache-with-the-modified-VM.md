### **Prerequisites:**
* Node
* Npm
* Kevm-vm

### **Setup:**
* Clone the required repositories and initialize them:
   1. ganache-cli `git@github.com:trufflesuite/ganache-cli.git`
      1. `cd ganache-cli && npm install && cd ../`
   2. ganache-core `git@github.com:trufflesuite/ganache-core.git`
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
### **Getting the test files:**
* clone *openzeppelin-solidity* repo `git@github.com:OpenZeppelin/openzeppelin-solidity.git`
* install the dependencies and compile the contracts 
  ```sh
  $ cd openzeppelin-solidity/
  $ npm install
  $ node_modules/.bin/truffle compile 
  ```

* download and place [this simplified test file](https://gist.github.com/anvacaru/24a09c588e9590dad296200c1a9c86a5) anywhere in the `openzeppelin-solidity/test` folder (*optional*)

### **Running ganache-cli with the modified VM:**

* Open a terminal and launch the `cli.js` executable which was built earlier in `ganache-cli`

* Open a second terminal and launch the `kevm-vm` instance with the arguments for **port** `8080` and **address** `127.0.0.1`

* Open a third terminal in which you send a `truffle test` command
  ```sh
  $ cd openzeppelin-solidity/
  $ node_modules/.bin/truffle test /path/to/test/file
  ```
