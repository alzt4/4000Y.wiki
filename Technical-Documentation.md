The backend for Submitly is primarily written in node.js- the following node modules have been used in order to bring this project to life: 

* Express - For hosting the web application with the EJS template engine.
* Knex - For connecting to the mySQL database.
* Webpack - For compiling client-side CSS and JS.
* Formidable - For handling incoming requests client-side to server-side for file and data uploads.


## Folder Structure 
The folder structure (with relevant files highlighted) is as follows:

```
client/
|
├─ dist/
│  ├─ js/
│  │  ├─ <compiled js file>
│  ├─ <ejs file>
|
├─ src/
│  ├─ css/
│  ├─ <source js file>
|
├─ node_modules/
|

Docker/
|
├─ Scripts/
|
files/
|
├─ submissions/
│  ├─ <submission id>/
|
├─ unit_tests/
│  ├─ <assignment id>/
|

Plagiarism_Checker/
|
├─ plagiarism_algorithms/
|  |
│  ├─ current_submissions/
|  |
│  ├─ previous_submissions/
|
├─ scripts/
|  |
│  ├─ plagiarism_config.sh
│  ├─ plagiarism_launcher.sh
│  ├─ profiles.json
│  ├─ runDockerCpp.sh
│  ├─ runDockerPy.sh
│  ├─ setUp.sh
│  ├─ runOnCourse.sh
|  
  
Server/
|
├─ node_modules/
├─ routes/
├─ webpack.config.js
├─ knexfile.js
├─ db-config.js
```


