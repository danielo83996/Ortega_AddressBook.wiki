# # **Section A: Description**
## A.1)State of System
the way my program works is I it makes a call to a function called initaddressbookexercise which then creates a for loop always taking in user input until the user input f regardless of uppercase or not, the same goes for the other options when it comes to users choosing to load a file the reading in files in my program works on that front by opening it in a different class and then creating a new entry and using setters to set the assigned value to them and adding it to a list of entries, if there are more than one entries on a file then my function will keep going because it is in a while loop creating a new entry again, and starting the whole process over again. After testing it through giving the filepath name to the program and measuring the expected size with the actual size of the entry list showed me that the program worked since they matched. As for when users want to add entries without files I decided to use the public class menu to ask and store the characteristics of an entry that is then loaded into a variable so we can add the contact using info the user added. This worked through my testing by just measuring the size of the entry list with the expected size showed me it worked since they were the same. as for if the user prompts to remove an entry it asks the user first for the entries last name then calls the remove method which will show the entries that match the last name or starts with the same letters as the last name, once the user sees the entries they can remove, they can choose which one by giving a number that number is then used to traverse through the added contacts and removes the appropriate one. The testing on this one was a bit more difficult than the others since I had to copy paste the code because it relied on user input, so I had to give defualt values to the inputs. So the test was split into to, first I tested to make sure that the program removed a file at all by measuring the list size before and after the program ran which came out fine, then I had to add 2 entries with the same lastname to make sure it did not remove both which worked fine. When the users enters to find an entry it is similar to the remove function, but instead of asking the user to choose an entry to remove it just shows the apporoparte entries that match the last name. however one of the programs that failed my testing was displaying the menu I assume because the format of a return function differenlty then a String, but since it did not break my program I did not work on it
## A.1)State of System
With the the purpose of using vectors I new it would be easier to add and remove elements in it, having a time complexity of O(1), however the down side of it was finding a printing out the list since that had a time complexity of O(n) needing to go through all elements to print it out. Despite the downsides, the efficieny gained from constant addition is better since I knew for the program I would allow duplicates so I would not be traversign through the list as much as someone who might delete duplicates, and for most of the data strucutres it takes O(n) to traverse through the entire list to outprint it.
# **Section B: JavaDoc URL**
[My JavaDoc](https://www.jetbrains.com/help/idea/2023.3/viewing-structure-and-hierarchy-of-the-source-code.html)
# Section C: UML/Design
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/AdressEntry.png)
# Section D: Working Screenshots:
## D.1) Work instance 1:
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/readFileWorks.png)
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/entriesFile.png)
## D.2)Work instance 2:
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/addFuncWorks.png)
## D.3)Work instance 3:
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/deleteFuncWorks.png)
## D.4)Work instance 4:
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/findFuncWorks.png)
# Section E: Commit History
![](https://github.com/danielo83996/Ortega_AddressBook/blob/main/repositoriyCommits.png)
# Section F: 
[Link](https://youtu.be/TG1KLSO0A3I)