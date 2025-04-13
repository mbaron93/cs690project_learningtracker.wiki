# Deployment Documentation
This document is for running and maintaining the application. 

## Download the Executable
* Go to the [latest release](https://github.com/mbaron93/cs690project_learningtracker/releases/tag/v2.0.0)
* Download the zip file SecondBrain.zip
* Unzip it in your local using Windows PowerShell

## Run the application
* Install [.NET Runtime v9.0](https://dotnet.microsoft.com/en-us/download)
* Go inside the directory in which it has been unzipped
* Run "dotnet SecondBrain.dll" in your terminal

***

# User Documentation 
On run, the following menu option is given to the user. The goal of the app is to allow the user to upload and edit sources of information (books, or online articles) they consume, to set reading and learning goals, and to receive reports on their progress. The menu provides the four main options of adding an information source, editing an information source, setting a goal or viewing a learning report. 
<br>
![image](https://github.com/user-attachments/assets/0d8df098-61e6-48ea-97b2-db3e6c9edd52)

## Add a new source
The program allows the user to select from a Book or Article. 
<br>
![image](https://github.com/user-attachments/assets/df2faed2-3717-492e-b183-877ecf5aee53)
<br><br>
In both cases, the user can type in an author and a title name. The user also can add notes to the file that will be persistently saved. 
<br>
![image](https://github.com/user-attachments/assets/350d3e16-add1-4673-9177-24bbf6a8907f)
![image](https://github.com/user-attachments/assets/fb828f57-e337-49d4-b557-7d62e17193ea)
![image](https://github.com/user-attachments/assets/9084a3ba-9904-4976-b630-f33b17fe2af6)
<br><br>
If the user chooses Book, they will be prompted to enter in total chapters followed by how many chapters have been completed. Inputting an amount under zero or greater than the number of chapters will reprompt the user. 
<br>
![image](https://github.com/user-attachments/assets/f7bf22ee-0db3-4fb7-8857-d148b42dacd6)
<br><br>
If the user chose article, they will be prompted to put in a percentage value between 0 and 100. 
<br>
![image](https://github.com/user-attachments/assets/b270738a-3c5c-4af3-b313-332c135715d3)
***

## Edit a Source
The program allows the user to edit an existing source or head back to home
<br>
![image](https://github.com/user-attachments/assets/934d3696-38c0-48b9-ae73-003face868ff)
<br><br>
Upon selecting an existing source, the user can choose to edit the source or remove it from the list 
<br>
![image](https://github.com/user-attachments/assets/d7fde1b0-4298-4d80-86b7-cd1bca9ac58b)
<br><br>
If the user edits the source, they can choose to update their note and provide a new description to the source's note
<br>
![image](https://github.com/user-attachments/assets/79f6c84e-93fd-4269-a44e-143ab3602645)
![image](https://github.com/user-attachments/assets/ca179c43-ba91-4369-b8da-d75647c4e1d0)
<br><br>
It also gives an an opportunity to update progress. If the user chooses to do so, they can input a new percentage between 0 and 100 if representing the percent of the article or book completed
<br>
![image](https://github.com/user-attachments/assets/6350190c-b687-4c35-8909-3f066019c298)
![image](https://github.com/user-attachments/assets/9529595d-5610-4698-974c-465f5ea2b1a9)
***

## Set or Edit a Goal
Upon selecting the Set a Goal option, the user has the option to add a new goal, edit an existing goal, or change the overall amount of goals
<br>
![image](https://github.com/user-attachments/assets/29e0955c-de3e-4713-93f7-49ad85cc1273)
<br>
***
When new goal is selected, the user is first prompted to type in text that represents their goal
<br>
![image](https://github.com/user-attachments/assets/862b8a76-49ee-4b44-af26-b92dfc38ebea)
<br><br>
The user is then prompted to type in the month and date of the goal. This assumes that it is the nearest instance of this month and date in the future
<br>
![image](https://github.com/user-attachments/assets/5c5d63bd-7bb0-41ad-9013-decc81d3eacb)
<br>
***
The user is returned to the home page after creating their goal. If they would like to edit an existing goal, they can select edit existing goal from the same Set a Goal Menu
<br>
![image](https://github.com/user-attachments/assets/d2193cd4-9b7b-4e55-acb2-28b52209f9dd)
<br><br>
The list of goals is printed out the user can select from
<br>
![image](https://github.com/user-attachments/assets/ab5eb9d0-e226-429b-9ec3-4771ddd7a63d)
<br><br>
The user is prompted to mark completed, change goal date or exit without making any changes. If they select mark completed, the goal is marked as complete and the user is returned to the home screen. 
<br>
![image](https://github.com/user-attachments/assets/e8006b24-b217-45de-986e-37f43ef0e89d)
<br><br>
If the user chooses to edit the goal date, the user is prompted to re-enter the date by which they would like to complete this. Again, it saves the next instance of this date. It returns the user to the home screen. 
<br>
![image](https://github.com/user-attachments/assets/12ef98fe-42ae-4da4-8fc5-d201e90126a4)
<br><br>
***
In the program, the overall number of sources of information read can be compared to an overall goal. The default overall goal is 100 sources. The user can change this value by selecting the third option in the edit a goal method. The program will not change if the goal is 0 is inputted, and will reprompt the user if a negative number is put in. 
<br>
![image](https://github.com/user-attachments/assets/d2013584-37b4-49e1-b892-ff72d2e082d4)
***


## View Learning Data
When learning data is selected, a summary of information read, an overall sources to read goal, and a percentage of learning goals hit is demonstrated. The option to receive three more reports about 1.) All Sources Completed, 2.) All goals selected and 3.) Goal Progress is given. 
<br>
![image](https://github.com/user-attachments/assets/298d7ffd-b327-4074-bdbf-ad3bc8d616b9)
<br>
***
If view all sources completed is selected, a table summarizing all sources completed is given and the user is returned to the main menu. 
<br>
![image](https://github.com/user-attachments/assets/f2b7eb7d-c281-4bfb-96e1-66107729b503)
<br>
***
If view all goals is selected, a table summarizing all goals, their completion status, and their original intended goal date are printed. 
<br>
![image](https://github.com/user-attachments/assets/4aabbd14-2f5c-4c3b-b833-96cd64934b74)
<br>
***
If view goal progress is selected, the program reminds the user of how many of learning goals they have reached, and prints out incomplete ones with the earliest due dates to remind them to complete them. 
<br>
![image](https://github.com/user-attachments/assets/277815f0-c540-4113-aa46-78b09626627d)
***


## Exit or Reload
Upon the completion of each option, the program will return them to the original home page with the four main options. 



