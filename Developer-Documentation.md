This is for those who want to continue developing on top of the SecondBrain program! The Second Brain program allows a user to keep track of learning sources and learning goals, allowing them to review their history and progress!

# Code Summary
***
The codebase is split into **SecondBrain** and **SecondBrain.Test**
* SecondBrain holds the following sections
  * The Program File, which initiates the User Interface
  * The UI Folder, which holds an initial UI class and four classes that manage the different menu options
  * The Domain Folder, which features the base Source and Goal classes, as well as the GoalManager and DataManager classes which handle their collections. 
  * The Data folder, which holds the two CSV Files representing Goal Data and Source Data and the FileAccess class that loads and edits them. 
* SecondBrain.Test features unit tests for FileAccess, GoalManager, DataManager, and UI, handling the business logic and file access functions of the program. 

***

# Code Access
* Visit [deployment documentation](https://github.com/mbaron93/cs690project_learningtracker/wiki/Deployment-and-User-Documentation) to find the latest release and make sure .NET specs are up to snuff. 
* Access .\SecondBrain\SecondBrain to access the program files. Use **dotnet run** to verify the program works as expected. 
* Access.\SecondBrain.Test and use **dotnet test** to verify all 18 test cases pass. Branches must pass all tests to be merged into the original upon a pull request. 
***

# Editing Code and Creating a Branch
The repository is protected so that only pieces that pass all unit tests can be passed to the main branch. Please create your own branch and follow the following steps to contribute. 
* Create a branch
* Test locally with unit testing
* Commit and push changes to the branch
* Create a pull request - This will test against unit tests before the merge option appears. 

# Extension Guidelines 
In order to add a feature to your branch, follow the following guidelines
* Identify a functional requirement that contributes to the business requirement. See [issues](https://github.com/mbaron93/cs690project_learningtracker/issues) for examples and requirements that have been completed. 
* Identify changes in existing domains OR additional domains required to handle. Add or edit file in the Domain folder.  
* Identify if an additional collection feature is required. If collection change involves the **Source** class, add features to **DataManager**. If the collection or analysis involves the **Goal** Class, add changes to **GoalManager**. Create a new collection managing class if it involves a new domain. 
* Identify UI portion that requires change and edit appropriate of four classes to access collection analysis OR create a new UI subclass and add it to the options in the UI folder. 
* Add additional tests to **GoalManagerTest** or **DataManagerTest**, respectively, to test new Domain features OR add an entirely new test file with unit tests for each function of a new domain collection model. 
* Document changes in Domain Model and User Interface in wiki. 
***

# Creating a Release
* Call **dotnet publish** inside the .\SecondBrain folder
* Call **zip -r SecondBrain.zip** to create the executables. 
* Create a new release with a number indicating progress
***

# Suggestions for v3.0.0
* Create menu item class to modularize UI options
* Upload menu options from persistent file to modularize
* Add additional data analysis features to show goal progress. A strong one would be adding a type to goals and showing different progress on types of goals. 
* Create genres/book classifications in sources to allow analysis of reading trends. 
* Add a collection of time stamps to the source beyond the start date that allow to track progress of individual reading sources as one reads each section or chapter. 
* Implement inheritance and polymorphism with Source types to give greater specificity of information
