### **Prerequisites:**
* Node
* Npm

### **Installing KEVM-VM**
* Follow the instructions from the evm-semantics [Readme.md](https://github.com/kframework/evm-semantics#installingbuilding) and build the LLVM backend
* To build the `kevm-vm` use the following command in the `evm-semantics` repo
  ```sh
  $ make build-node
  ```
**Note:** For more debug information, you need to build `K` with the flag `-Dproject.build.type=Debug`
  ```sh
  $ mvn package -Dproject.build.type=Debug -DskipTests
  ```

### **Building Ganache and EthereumJS-VM:**
* Clone the required repositories and initialize them:
   1. ganache-cli `git@github.com:trufflesuite/ganache-cli.git`
      1. `cd ganache-cli && npm install && cd ../`
   2. ganache-core `git@github.com:trufflesuite/ganache-core.git`
      1. `cd ganache-core && npm install && cd ../`
   3. modified ethereumjs-vm `git@github.com:runtimeverification/ethereumjs-vm.git`
      1. `cd ethereumjs-vm && npm install `
      2. generate the protobuf file 
      ```sh
      $ protoc --js_out=import_style=commonjs,binary:. lib/proto/msg.proto
      ```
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

### Troubleshooting
If the following error is received while building the `kevm-vm` 
```sh
/usr/lib/llvm-6.0/bin/ld.lld: error: undefined symbol: output_file
>>> referenced by finish_rewriting.ll
>>>               /tmp/finish_rewriting-babbff.o:(finish_rewriting)
clang: error: linker command failed with exit code 1 (use -v to see invocation)
Makefile:243: recipe for target '.build/vm/kevm-vm' failed
make: *** [.build/vm/kevm-vm] Error 1
```
You have to:
* fetch the latest commit for the `llvm-backend`:
  ```sh
  $ cd k/llvm-backend/src/main/native/llvm-backend/
  $ git fetch; git checkout vm
  ```
* rebuild `K`, `evm-semantics` llvm build and `kevm-vm`