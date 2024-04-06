Submitly has been designed around being deployed in a Debian 12 based environment. It will run on Windows-based environments, but this is not supported and unit-testing scripts will fail to run.

A clean, fresh install of Debian 12 is recommended.

### Installation Instructions:

* Install the following pre-requisites globally:
  * Node
  * Docker
  * Python
  * node-dev (npm module - recommended for development use)
* Clone the Github repository by running the following command:
  ```
    git clone https://github.com/alzt4/4000Y/
  ```
* Initialize a mySQL server and import the provided .sql file in the repository. Take note of the URL of the server as this will be used later.
* In `server/knexfile.js`, configure the host, port and credentials of the mySQL server in the `development` configuration
![image](https://github.com/alzt4/4000Y/assets/75085069/fc591371-2df9-4590-9c2b-1d2ab48bbd6a)
* Compile the required JS files by doing the following:
  * cd to `/server/`
  * Run the following command:
  ```
  npm run build
  ```
  * You may then exit webpack by hitting Ctrl+C. You may leave it running to compile JS on the fly if developing further.
* Initialize the Submitly server by running the following command if you have `node-dev` installed:
  ```
  node-dev app.js
  ```
  Alternatively,
  ```
  node app.js
  ```
* You can now connect to the server on localhost.

