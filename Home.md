# Getting Started
1. Download the publish file [here](https://eckoo-my.sharepoint.com/:f:/p/adrian/Ek-oY5zxKrZJtvbDv5MMhN4B-NRD93LZkctgEdzj8DQsRA?e=G1MAPL).
2. In the location you downloaded the publish folder, place your unsorted-names.txt file into the same directory.
3. Open command prompt and cd into the directory of the publish folder and run the following command. name-sorter ./unsorted-names.txt

NOTE: If you have named your text file as something else, please replace the name of the file in place of 'unsorted-names.txt'.

# Classes & Methods
Main()
- The main method simply retrieves the file name from the given parameter as the application is executed then gets the directory of the application and finds the according file. The application then simply reads every line and assigns it into a string array which is then passed across to different methods to help assign the names into an object the framework can use. At the end, it will do a print line of every name for the user to see. If the application can't find the file, it will spit out a generic Uh Oh! with an exception.

Class Person
- This class was created to in accordance of the problem, as a list of names were needed to be sorted via their last names then by their given names. So two attributes are created to help accomplish that goal.

ConvertStringsToClass()
- This method takes in a parameter of an array of strings. It starts by instantiating a new List of Person class then begins a foreach loop that will iterate through each line to separate the last name with all other given names. The method assumes that a space in between each name is used to separate their names where the last one is provided as their 'last name'. A method is also called within this to help assign the other names as given names.

AssignGivenNames()
- This is a simple method that assigns all other names except for the last provided name, as given names. This class was provided to help make the program easier to read and is only given one task to complete.

# Assumptions
- Each person can only have one last name and multiple given names.
- Each person has at least one name that's given to them.
- The application only takes one parameter which is the complete file name. eg. 'unsorted-names.txt'.
