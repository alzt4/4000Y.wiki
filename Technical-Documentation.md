The backend for Submitly is primarily written in node.js- the following node modules have been used in order to bring this project to life: 

* **Express** - For hosting the web application with the EJS template engine.
* **Knex** - For connecting to the mySQL database.
* **Webpack** - For compiling client-side CSS and JS.
* **Formidable** - For handling incoming requests client-side to server-side for file and data uploads.


##  Module division and Folder Structure 

Submitly retains four main modules:

* **Client**
* **Server**
* **Plagiarism Checker**
* **Docker/Unit Testing**
  

The folder structure (with relevant files highlighted) is as follows:

```
client/
|
├─ dist/
│  ├─ js/
│  │  ├─ <compiled js file>
|  |
│  ├─ partials/
|  |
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

## Docker

See [Docker - Unit Testing](#) for more information.

## Plagiarism Checker

See [Plagiarism Checker](#) for more information.

## Client

EJS file templates are kept in `client/dist/`. Source JS and CSS files for Webpack are stored in `client/src/`. See [Setting up Webpack](#) for more information.

## Server

##### Routes
Routes are stored in `server/routes/` and are imported into `server/app.js`. Various endpoints (such as `/assnSubHome`) are mapped to a route, which may then pull an EJS file template in Client and then insert the appropriate data in after fetching it from the database.

##### Database Connections
`server/knexfile.js` holds the database configuration. See [the user manual](#) for more information. 

Routes connect to the database via knex by importing `server/db-config.js` like below:

```
const db = require('../db-config.js');
```

You can then use the `db` object to query the database with knex like below:

```
var fetchCols = ['course.id as courseId',
'course.name as courseName', 'course.department'];

var submissionRow = await db('course')
    .select(fetchCols)
    .where({
    'course.professor': userID
});
```



## Inter-module communication

Unit-testing and plagairism in handled in `routes/upload.js` by using `child-process` and spawning child processes for the [Unit Testing](#) and [Plagiarism Checking](#) scripts. 

The scripts have been set to output the contents of their results as JSONs encoded in base64 into stdout, which is then captured by `child-process` and decoded. 



