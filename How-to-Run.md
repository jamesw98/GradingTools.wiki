This will quickly go over how to run the grader, using an example from CS3304.   
## JSON
Before you do anything, you need to create a JSON info file, an example is below. The JSON file needs to be in the same directory as `gradingtools.py` 
```json
{
    "timeout": 5,
    "assignment_id": 1300894,
    "compiler": "rustc",
    "generator": "p1_generator",
    "generator_output": "input.txt",
    "generator_args": ["input.txt"],
    "reference_exe": "r_file",
    "reference_exe_args": ["input.txt", "ref_output.txt"],
    "reference_exe_output": "ref_output.txt",   
    "student_exe_args": ["input.txt", "output.txt"],
    "stdin": false,
    "stdout": false,
    "output_filename": "output.txt",
    "total_points": 20,
    "points_per_line": 1
}
```
I go in depth on what each variable means on the JSON wiki page, but I'll go over the important ones here again:
  
`compiler`: the compiler to be used for this assignment   
`generator`: this is the tool that is used to create input for the assignment, this needs to be in the same directory as `gradingtools.py`   
`reference_exe`: this is the reference executable or instructor executable, this needs to be in the same directory as `gradingtools.py`  
`*_exe_args`: these are the arguments to be passed to the reference executable and student executable respectively 

## Running
How to run GradingTools, here I will go over the arguments and flags used by the grader. Here is an example of a command used to grade the assignment related to the JSON above:
```
./gradingtools.py -d p1_rust/ -j rust.json
```  
Here are all the arguments used for the tool:  
`-d`, `--directory`: required, the directory to grade  
`-j`, `--json`: required, the json info file  
`-f`, `--force-regrade`: forcefully regrades all submissions, regardless if they have changed on Canvas or not  
`-l`, `--local`: grade only local files, do not interface with Canvas or any other LMS     
`--debug`: the same as `-f`, but does not upload to any LMS


