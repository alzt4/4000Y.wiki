# Docker- Unit Testing

The actual running of tests are done in Docker containers. We have a number of scripts written to facilitate this: runDockerPy.sh, runDockerCpp.sh, and runOnCourse.sh. 

The two runDocker scripts run on a single student’s directory, and dumps a result jsonfile in it. The result json filename is automatically set to the name of the directory it is in, which should be the student’s name. 
runOnCourse.sh runs on a course, filled with multiple students. It then combines all the individual json files into one, named result.json. 
These two scripts allow for instructors to run unit tests on all student submissions at once, or for them to run each test individually. 

Currently the system assumes you have the following file structure for Courses:
<pre>
Example Course
Lstudent1
   L student_module
       L main.py
       L otherFile.py
       L requirements.txt
Lstudent2
   L student_module
       L main.py
</pre>
### DockerfilePy
The docker file is a multi-stage build.
The first stage checks a requirements.txt file for any required external libraries, and downloads them. 
The second stage copies over those files, but does not install pip. This is to ensure that students do not have access to pip. 
In both stages, we have to manually download and build Python 3.12 from the python site. This is due to the fact that the class variable ‘collectedDurations’ is only available from 3.12 onwards. However, using apt to get Python gets 3.11 instead. Hence, we have to install 3.12 directly from the source, and build it manually. Docker automatically caches the download files, so this will only run once. This can be changed once Debian’s default package sources update to Python 3.12, or we can also change to a Python 3.12 Docker image. We chose not to use a Python 3.12 Image, for future flexibility. This ensures that the system can be extended to other courses in the future, for example testing shell scripts for Systems Programming, without overwhelming the server with multiple images. 

Then, the Dockerfile copies over the files to be tested, and runs them. 

The Dockerfiles for Python and C++ testing as using conditionals in Docker is too messy. You need to run an if else check in a system shell, then retrieve the results of that in order to work with if elses. Furthermore, there is no way to skip stages, as Docker does not have conditionals. Therefore, it is simpler to split the build into multiple files, or at least until the Docker developers update their product.

### DockerFileCpp
The same thing as above, except this uses g++ to build the app.

### runDockerPy.sh
This script takes two command line arguments: the absolute path to the unit test file, and the absolute path to the folder to be tested. Attempting to use relative paths break as rm does not play well with relative paths in a script, which means clean up is more difficult. Furthermore, having to implement checking for both absolute and relative paths is too troublesome, especially when the script will be run using a backend database that stores the full absolute path anyway.

It then copies the relevant Dockerfile and unit test file, builds and runs the container, copies the log file from the container to the host, then cleans itself up. The image is not pruned to save time downloading, but all containers are pruned. 
The script copies the files over as the unit test files need to import the student’s file in order to properly log to file (i.e. you can’t run unit test as a module from the command line, you have to run the unit_test.py file itself in order to make sure that main() runs). It copies over the Dockerfile as it is easier than changing the Dockerfile’s variables, but this can be changed in the future. You would have to set up the Dockerfile such that it accepts variables, and accept the path to the right folder. 



### Python unittest custom classes
The way we have implemented the logging of Python tests is that we wrote a custom TextTestRunner class, overriding the default run method in order to write the results to a save file. Our rationale is that it would be easier for instructors and TAs to import a class, rather than copy paste a code template. 
```
class customTestRunner(unittest.TextTestRunner):
    def run(self, test):
        result = super().run(test)
        resultDict = {
            "successes": result.testsRun - len(result.errors) - len(result.failures) - len(result.skipped) - len(result.unexpectedSuccesses),
            "failures": len(result.failures),
            "errors": len(result.errors),
            "skipped": len(result.skipped),
            "durations": result.collectedDurations
        }
        json_object = json.dumps(resultDict, indent=4)
        with open("result.json", "w+") as outfile:
            outfile.write(json_object)
        return result
```



_The code for the custom class_

```
if __name__ == '__main__':
    suite = unittest.TestLoader().loadTestsFromTestCase(testCases)
    customTestRunner(verbosity=2).run(suite)
```



_Example of how to use this unittest class_
Whether it is a TestCase or a TestSuite, the instructors can write their tests and load it into the TestRunner, which will handle all the logging for them. 

Other attempts at logging included custom setUp and setUpClass() functions, but we realized that Python 3.12 already collects the information we need automatically, which is why we decided to use this. Another failed attempt was redirecting stdout to a file, but the issue is that Python does not enjoy printing in a Docker container. According to the Internet, the right solution is to use the Docker env variable PYTHONUNBUFFERED=1, or force Python to flush the buffer every print, but this did not seem to work. Rather than mess with stdout, I decided to directly output to a file instead. 

### C++ GoogleTest Custom main
```
#include <iostream>
#include "gtest/gtest.h"

int main(int argc, char** argv) {

    ::testing::GTEST_FLAG(output) = "json:result.json";
    testing::InitGoogleTest(&argc, argv);

    return RUN_ALL_TESTS();
}
```

Instructors only need to upload a unit_test.cpp file, which contains GoogleTest Macros. Example: file:
```
#include "gtest/gtest.h"
#include "Source.h"


TEST(testTestSum, simpleAdditionTest)
{
    EXPECT_EQ(test_sum(1, 2), 3);
}

TEST(testTestSum, expectedFailTest) {
    EXPECT_EQ(test_sum(1, 3), 3);
}
```
The structure of the json output file can be found here:[ http://google.github.io/googletest/advanced.html#generating-a-json-report]( http://google.github.io/googletest/advanced.html#generating-a-json-report)

### runOnCourse.sh
Similar to runDockerPy.sh and runDockerCpp.sh, runOnCourse.sh takes two arguments: the absolute path to the unit test file, and the absolute path to the Course folder, containing student folders. It then detects which version of runDocker script to run based on the file extension of the unit test file, and runs that script on every student’s folder. The script then merges all the result json files into one big one, and cleans up the individual result files. 

runOnCourse also checks if the package jq is installed, as it is required to combine the json files. We use jq in order to combine json files into one large one, called result.json. This json file contains the name of the student as a key, then a dictionary of results for that particular student. The name of the student is retrieved from the name of the directory one level up. 
```
REQUIRED_PKG="jq"
PKG_OK=$(dpkg-query -W --showformat='${Status}\n' $REQUIRED_PKG|grep "install ok installed")
echo Checking for $REQUIRED_PKG: $PKG_OK
if [ "" = "$PKG_OK" ]; then
  echo "No $REQUIRED_PKG. Setting up $REQUIRED_PKG."
  sudo apt --yes install $REQUIRED_PKG
fi

jq -n 'reduce inputs as $s (.; .[input_filename|split("/")|.[-1]| rtrimstr(".json")] += $s)'\
     ${COURSEFOLDER}/*/*.json > result.json
```
How this works: we use wild cards to grab all json files as inputs, and we use reduce in order to combine them. The .[input_filename|split("/")|.[-1]| rtrimstr(".json")] part is what controls the name of the file - we get the input filename, which is the full path to the json file. We split by backslashes, and grab the last portion in order to get the file name. We then strip .json from that, in order to get the student name. Result.json is dumped to the same folder as the runOnCourse.sh script, but this can be changed. All we need to do is to move the file over to a new location in the script.

The json file is output with the structure for python files:
```
{
	“student 1” : {
	“successes” : 0,
	“failures”: 0,
	“errors” : 0,
	“skipped” : 0,
	“durations” : [
	[ (Function name), (time) ],
[ (Function name 2), (time 2)]
]
},
“Student 2” : {
	“successes” : 0,
	“failures”: 0,
	“errors” : 0,
	“skipped” : 0,
	“durations” : [
	[ (Function name), (time) ],
[ (Function name 2), (time 2)]
]
}
}
```

Student 1 and Student 2 are the names of the files. runDockerPy.sh and runDockerCpp.sh should both output a json file, with the student’s name as the name of the file, so this should be automatic. 


### Further Extending this Program
To further extend this program, the following needs to be done:
A new Dockerfile needs to be created, which handles all the compiling and running of the unit test script
A new runDockerXXX.sh file needs to be created, which calls the right Dockerfile, and moves the right unit test and other files to the right directories
A new condition needs to be added to runOnCourse.sh, which will call the right runDockerXXX.sh file

| Command | Description | Output |
| ------- | ----------- | ------ |
| sudo ./runDockerPy <absolute path to a python unit test file> <absolute path to test directory> | Runs a Python unit test in a Docker container. Test directory should contain another directory named “student_module”, which contains all of the student’s files. main.py should be in this student_module directory, and not one level deeper. <br><br> Directory structure:<br>Student name<br>L student_module<br><code>&nbsp;</code><code>&nbsp;</code><code>&nbsp;</code>L main.py (ignore the weird whitespace to the left, I have no choice)<br><code>&nbsp;</code><code>&nbsp;</code><code>&nbsp;</code>L other stuff | <student name>.json, where <student name> is retrieved from the name of the directory runDockerPy.sh is ran on. In the example structure given on the left, it would simply be called “Student name.json” | 
| sudo ./runDockerC++ <absolute path to a cpp unit test file> <absolute path to test directory> | Runs a C++ unit test in a Docker container. Test directory should contain another directory named “student_module”, which contains all of the student’s files. All code files should be in this student_module directory, and not one level deeper. | <student name>.json, where <student name> is retrieved from the name of the directory runDockerCpp.sh is ran on. In the example structure given on the left, it would simply be called “Student name.json” |
| sudo ./runOnCourse.sh <absolute path to a unit test file> <absolute path to test directory> | Checks the file extension of the unit test to decide which version of Docker to run. Runs either runDockerPy.sh or runDockerCpp.sh on every student file in the directory. The Course directory should contain multiple of the same example directory as given above<br>Example:<br>Example Course<br>L Student 1<br><code>&nbsp;</code><code>&nbsp;</code><code>&nbsp;</code>L student_module<br>LStudent 2<br><code>&nbsp;</code><code>&nbsp;</code><code>&nbsp;</code>L student_module | Dumps a result.json file in the same directory as where the script is called from. |
| Sudo ./setUp.sh | Downloads Docker, jq, and GoogleTest | Docker, jq, and Google Test downloaded and installed
