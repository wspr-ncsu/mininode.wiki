## Steps:
### 1. Installation
* Clone the repository: `git clone https://github.com/wspr-ncsu/mininode`
* Navigate to the **mininode/src/** directory: `cd mininode/src`
* Install all the dependencies: `npm install`
* Install Mininode globally to use it as CLI tool: `npm install -g`
* Verify the installation: `mininode --version`

### 2. Testing the installation
We provide **test-module/** and test scripts for each of the reduction modes to verify the installation of Mininode. Each script will generate the reduced version of the application under the new folder.
 
* To build the dependency graph of the test-module without reducing it, run `npm run test:dry`
* To reduce the test-module with coarse-grain mode, run `npm run test:coarse`. Coarse-grain mode performs reduction on file-level, i.e. removes only unused files (modules).
* To reduce the test-module/ with fine-grain mode, run `npm run test:fine`. Fine-grain mode performs reduction on function level, i.e. removes unused functions from used files. 

You can analyze the results of the fine-grain and the coarse-grain reduction modes by navigating to the folders `mininode.fine/` and `mininode.coarse/`, respectively. The folders created automatically during the reduction of the test-module application. Notice that both versions deleted unused files (modules), and fine-grain reduction removed unused functions as well. 


### 2. Install dummy application
* Clone the dummy application: `git clone https://coming-soon`
* Navigate to the cloned directory and Install all the dependencies: `cd coming-soon/ && npm install`
* Test if the application is working correctly. The application works correctly if you can delete the specified directory recursively

### 3. Reduce the dummy application
* 
  
