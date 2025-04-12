# Deployment Documentation
This document is for running and maintaining the application. 

## Download the Executable
* Go to the [latest release](https://github.com/mbaron93/cs690project_learningtracker/releases/tag/v1.0.0)
* Download the zip file SecondBrain.zip
* Unzip it in your local using Windows PowerShell

## Run the application
* Install [.NET Runtime v9.0](https://dotnet.microsoft.com/en-us/download)
* Go inside the directory in which it has been unzipped
* Run "dotnet SecondBrain.dll" in your terminal

***

# User Documentation 
On run, the following menu option is given to you: 
***
![image](https://github.com/user-attachments/assets/0d8df098-61e6-48ea-97b2-db3e6c9edd52)

## Add a new source
The program allows you to select from a Book or Article. 
***
![image](https://github.com/user-attachments/assets/df2faed2-3717-492e-b183-877ecf5aee53)
***
In both cases, you can type in an author and a title name. You also can add notes to the file that will be persistently saved. 
***
![image](https://github.com/user-attachments/assets/350d3e16-add1-4673-9177-24bbf6a8907f)
![image](https://github.com/user-attachments/assets/fb828f57-e337-49d4-b557-7d62e17193ea)
![image](https://github.com/user-attachments/assets/9084a3ba-9904-4976-b630-f33b17fe2af6)
***
If you chose Book, you will be prompted to enter in total chapters followed by how many chapters you have found. Inputting an amount under zero or greater than the number of chapters will reprompt you. 
***
![image](https://github.com/user-attachments/assets/f7bf22ee-0db3-4fb7-8857-d148b42dacd6)
***
If you chose article, you will be prompted to put in a percentage value between 0 and 100. 
***
![image](https://github.com/user-attachments/assets/b270738a-3c5c-4af3-b313-332c135715d3)
***

## Edit a Page
The program allows you to edit an existing source or head back to home
***
![image](https://github.com/user-attachments/assets/934d3696-38c0-48b9-ae73-003face868ff)
***
Upon selecting an existing source, you can choose to edit the source or remove it from the list 
***
![image](https://github.com/user-attachments/assets/d7fde1b0-4298-4d80-86b7-cd1bca9ac58b)
***
If you edit the source, you can choose to update your note and provide a new description to the source's note
***
![image](https://github.com/user-attachments/assets/79f6c84e-93fd-4269-a44e-143ab3602645)
![image](https://github.com/user-attachments/assets/ca179c43-ba91-4369-b8da-d75647c4e1d0)
***
It also gives an you an opportunity to update your progress. If you choose to do so, you can input a new percentage between 0 and 100 if representing the percent of the article or book completed
***
![image](https://github.com/user-attachments/assets/6350190c-b687-4c35-8909-3f066019c298)
![image](https://github.com/user-attachments/assets/9529595d-5610-4698-974c-465f5ea2b1a9)
***

## Set a Goal
This is currently not implemented in V1.0.0 and just demonstrates goal pages. Adding goals will be part of V2.0.0's functionality. 

## View Learning Data
Right now, this only demonstrates a list of completed sources. Reporting data will be calculated and included in v2.0.0. 
***
![image](https://github.com/user-attachments/assets/35619cc3-122f-4d65-9940-92f94eca54b4)
***

## Exit or Reload
Upon the completion of each option, the program will return you to the original home page with options



