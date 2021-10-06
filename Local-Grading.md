If you want to only grade files you have locally, or don't have a LMS such as Canvas, you can run the grader with the `-l` or `--local` flag. This will grade only the files you have in the specified directory. Here is an example:  
```
./gradingtools.py -d local_example/ -j local_grading.json --local
```  
As a note, if you are going to do this, all the student's submissions must be in the following format:  
```
<student name/submission name>_<ID#/identifier>.<file extension>
```  
An example can be found in this repo in the `local_example` directory 