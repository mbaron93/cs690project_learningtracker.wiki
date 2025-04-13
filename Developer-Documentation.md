This is for those who want to continue developing on top of the SecondBrain program! The Second Brain program allows a user to keep track of learning sources and learning goals, allowing them to review their history and progress!

# Code Summary
***
The codebase is split into **SecondBrain** and **SecondBrain.Test**
* SecondBrain holds the following sections
  * The Program File, which initiates the User Interface
  * The UI Folder, which holds an initial UI class and four that represents the different menu options
  * The Domain Folder, which features the base Source and Goal classes, as well as the GoalManager and DataManager classes which handle their collections. 
  * Data, which holds the two CSV Files representing Goal Data and Source Data 
* SecondBrain.Test features unit tests for FileAccess, GoalManager, DataManager and UI, handling the business logic and file access functions of the program. 

***

# Code Access
***
* Visit [deployment documentation](https://github.com/mbaron93/cs690project_learningtracker/wiki/Deployment-and-User-Documentation) to find the latest release and make sure .NET specs are up to snuff. 
* Access .\SecondBrain\SecondBrain to access the program files. Use **dotnet run** to verify the program works as expected. 
* Access.\SecondBrain.Test and use **dotnet test** to verify all 18 test cases pass. 