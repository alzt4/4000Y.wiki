### 'plagiarism_config.sh' Script Usage Documentation

The plagiarism_config.sh script is a utility for managing plagiarism detection profiles. Each profile contains configuration details such as the file path to the plagiarism detection algorithm, the directory of assignment submissions, the output directory for plagiarism reports, and other relevant settings.

#### Prerequisites
- Ensure that `jq` is installed on your system, as the script relies on it for JSON manipulation.
- The script should have execute permissions, which can be set using `chmod +x plagiarism_config.sh`.

#### Basic Commands
##### 1. Creating a Profile
To create a new profile, use the `-c` flag followed by the profile details. You can provide the details directly on the command line or use an additional `-p` flag to enter them interactively (you will be prompted for each entry).

**Command Line Entry:**
`./plagiarism_config.sh -c <profile_name> <algorithm_filepath> <assignment_directory> <output_directory> <previous_submission_directories> ,, <other_arguments>`

- **profile_name**: The name of the profile.
- **algorithm_filepath**: Path to the plagiarism detection algorithm script.
- **assignment_directory**: Directory where the current assignments are stored.
- **output_directory**: Directory where the plagiarism reports should be saved.
- **previous_submission_directories**: Comma-separated list of directories containing previous submissions for plagiarism comparison.
- **other_arguments**: Additional arguments required by the plagiarism detection algorithm. You would enter these arguments in order as if you were entering it to run the plagiarism detection algorithm on the command line.

**Example Usage**

`./plagiarism_config.sh -c myProfile /path/to/algorithm /path/to/assignments /path/to/output /path/to/previous /path/to/previous2 ,, arg1 arg2`

**Interactive Entry:**

`./plagiarism_config.sh -c -p`

You will be prompted to enter each detail.
 
##### 2. Updating a Profile
To update an existing profile, use the `-u` flag followed by the profile details. You can update the profile details interactively using an additional `-p` flag as well.

`./plagiarism_config.sh -u <profile_name> <algorithm_filepath> <assignment_directory> <output_directory> <previous_submission_directories> ,, <other_arguments>`

The command line entry works exactly like the `-c` flag, however the command will fail to execute if the profile_name given does not exist in the profile.

**Interactive Entry:**

`./plagiarism_config.sh -u -p <profile_name>`

You will be prompted to enter the new details for the specified profile. Simply return if you would like to keep an entry the same.
 
##### 3. Deleting a Profile

To delete a profile, use the `-d` flag followed by the profile name. This will remove the specified profile from the configuration.

`./plagiarism_config.sh -d <profile_name>`
 
##### 4. Viewing Profiles

To view all profiles, use the `-v` flag. This will simply display the raw 'profiles.json' file to the console

`./plagiarism_config.sh -v`

To view a specific profile, we use an additional `-s` flag along with the specified profile_name.

`./plagiarism_config.sh -v -s <profile_name>`

#### Note
- Ensure that filenames and file paths do not include any spaces.

### 'plagiarism_launcher.sh' Script Usage Documentation
The plagiarism_launcher.sh script is designed to run a plagiarism detection algorithm based on predefined profiles stored in a configuration file ('profiles.json'). This script facilitates the automation of plagiarism checks by utilizing the configurations and paths defined in each profile.

#### Prerequisites

- Ensure that `jq` is installed on your system for JSON processing.
- The plagiarism detection algorithm script should be accessible and executable.
- Ensure that 'plagiarism_launcher.sh' has execute permissions, set by running `chmod +x plagiarism_launcher.sh`.
- The script expects the configuration profiles to be stored in a JSON file (typically managed by `plagiarism_config.sh`).

#### Script Functions

The primary function of 'plagiarism_launcher.sh' is to execute the plagiarism detection algorithm based on a specified profile name. It handles the following tasks:

- Retrieving the profile configuration from a JSON file.
- Searching the specified assignment directories for student program files.
- Generating temporary files with paths to these program files for both current and previous submissions.
- Executing the plagiarism detection algorithm with the appropriate arguments.

#### Usage
To run the plagiarism check using a specific profile, execute the script with the profile name as an argument. There is also an optional parameter of an assignment_directory which will override the one given from the profile.

`./plagiarism_launcher.sh <profile_name> [assignment_directory]`

- **profile_name**: The name of the profile you want to use for running the plagiarism check. This profile should already exist in the configuration JSON file.
- **assignment_directory**: Directory where the current assignments are stored.

#### Detailed Steps
1. **Specify the Profile Name**: When you execute 'plagiarism_launcher.sh', you need to provide the name of the profile that contains the configuration for the plagiarism check. The profile includes paths to the plagiarism algorithm, the assignment directory, previous submissions directories, and any other necessary arguments.

2. **Program File Discovery**: The script will search the assignment directory (specified in the profile) for program files (e.g., .py files for Python source code) and will list these files in a temporary text file. A similar process occurs for previous submissions, where it aggregates file paths into another temporary text file.

3. **Run the Plagiarism Detection Algorithm**: With the temporary files prepared, the script then executes the plagiarism detection algorithm, passing the file paths of the temporary files containing current and previous submissions respectively, the output directory, and any other specified arguments. (It will be assumed that the plagiarism detection algorithm will take in at least 3 file paths as arguments).

4. **Output and Cleanup**: After running the plagiarism check, the script will output the results to the specified location. Temporary files used during the process are then cleaned up.

#### Notes
- The configuration JSON file (typically managed by 'plagiarism_config.sh') should be correctly set up and contain the necessary profiles.
- Ensure all file paths and directories specified in the profiles exist and are accessible by the script.
- You can modify the script to match the specific command-line interface of your plagiarism detection algorithm, especially if it requires special arguments or has unique execution conditions.

### 'plagiarism_checker.py' Script Documentation (Example plagiarism detection algorithm)

plagiarism_checker.py is a Python script designed to detect plagiarism in programming assignments. It compares files from current student submissions against each other and against files from previous submissions to identify potential plagiarism cases.

#### Prerequisites
- Python 3.6 or higher installed on your system.
- Access to the directories containing current and previous student submissions.

#### Features
- **File Comparison**: Compares text files through `SquenceChecker()` (from built in `difflib` library) to calculate similarity.
- **Plagiarism Threshold**: Determines the percentage similarity that indicates potential plagiarism.
- Report Generation: Outputs a JSON file listing potential plagiarism cases with associated similarity percentages.

#### Script Arguments
- **Student submissions file path**: Path to a text file listing the file paths of current student submissions.
- **Previous submissions file path**: Path to a text file listing the file paths of previous student submissions.
- **Output file path**: Path where the plagiarism report JSON will be saved.
- **Threshold (optional)**: A decimal representing the percentage similarity threshold for reporting potential plagiarism (default is 0.50 or 50%).

#### Usage
`python3 plagiarism_checker.py <student_submissions_file> <previous_submissions_file> <output_directory> [--threshold value]`
- **[student_submissions_file]**: Text file with paths to current student submission files, one per line.
- **[previous_submissions_file]**: Text file with paths to previous submission files, one per line.
- **[output_directory]**: The JSON file where the report will be saved.
- **[--threshold value]**: (Optional) Similarity threshold to consider as potential plagiarism (e.g., --threshold 0.75 for 75%).

#### Example Usage

1. **Prepare File Lists**: Create text files containing the paths of the current and previous student submissions. For example:
`current.txt >>`

`/path/to/current/submission1.py`

`/path/to/current/submission2.py`

`previous.txt >>`

`/path/to/previous/submission1.py`

`/path/to/previous/submission2.py`
 
2. **Run the Script**: Execute the script with the necessary file paths and a desired similarity threshold.

`python3 plagiarism_checker.py current.txt previous.txt /path/to/output/directory --threshold 0.60`
 
- This command will compare the files listed in current.txt and previous.txt, looking for similarities of 60% or more, and output the results to report.csv.

#### Output
- The script generates a JSON file containing potential plagiarism cases. The report includes the file names, similarity percentages, and the names of files that match the criteria.

#### Note
- Ensure the Python script has the necessary permissions to read all the specified files and write to the output directory.
- The script only reads text files (like .py for Python source code), so ensure the submissions are in a compatible text format.
