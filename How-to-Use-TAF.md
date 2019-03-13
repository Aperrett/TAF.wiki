# 5.0 RUNNING A TEST SUITE
## 5.1 Running the TAF in Ruby Native
Having created the Test Specifications and defined the Test Suite you are now in a position to run the program to test if the specifications work.



In the command line, navigate to your user workspace. From there type: taf <tests folder location> <browser>. This will execute the Test Framework with the selected Test Suite file.
 

The program should start running and print messages to the console window to show progress.
If successful, you will see an ‘Overall Test Summary’ message and no errors
You should also see the browser page opening and web pages being displayed, hopefully as expected.


## 5.2 Running the TAF in Docker
Having created the Test Specifications and defined the Test Suite you are now in a position to run the program to test if the specifications work.

In the command line, navigate to your user workspace. From there type: 

docker run --rm -v "$(pwd)"/target:/app/Results:cached taf taf Tests/<folder location> firefox-headless This will execute the Test Framework with the selected Test Suite file and Environment Variables and will expose the test results to a target folder in you current folder.


The program should start running and print messages to the console window to show progress.
If successful, you will see an ‘Overall Test Summary’ message and no errors
You should also see the browser page opening and web pages being displayed, hopefully as expected.
