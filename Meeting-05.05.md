# REQUIREMENTS

### 2 PROBLEMS:
1. Crawl people from Github profiles, >200. Crawl emails for the purpose of contacting them for their study
2. Crawl code for the purpose of code analysis. Predict patterns 

### User interface:
* Must have: command line interface (CLI)
* May have: GUI

Operative system: It must work on Windows, Linux, Mac

Criteria for filtering code:
* Search by programming language
* Further filtering (for example Java for web or java for mobile)
* Lines of code
* Target platform
* Possibly filter by classes used (for example in Java code)
* Possibly use some keywords

Criteria for filtering people:
* Years of experience
* Languages used in programming
* Possibly country
* Belonging to some collaboration in Github

### Information to be extracted:
Name, email, experience, prg languages

### Constraints
* The program should take as argument maximum number of items to be crawled
* Time constraints: Should use some delaying functions in our code so that we do not exceed the number of requests per hour as specified in the API

### Output:
The codes or the profiles should be saved as files in a folder. For the codes a descripting file should be associated including: project name, timestamp, lines of code

1 st ADVICE: Read carefully the API so that we are informed about the constraints and write
the contract accordingly

# Formal requirements

## Must have
* CLI
* Work on Win, Mac, Linux

## May have
* GUI

## Must not have
* Crawl private repos
* Crawl private user profiles