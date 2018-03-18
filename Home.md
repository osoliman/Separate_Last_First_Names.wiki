#Welcome to the Separate_Last_First_Names wiki!

#If you've a dataset in which first and last names are concatenated and you want to split them, here's the solution.

#This was a real problem with student names when I exported student names as .csv file from Canvas (Learning Management System) for the class I'm TAing at Harvard. We needed to have student names in "First Last" format but the exported file was "Last.First".
#This solution uses function ```separate``` of the library ```tidyr```.

#require ```tidyr``` package
#The code below is my favorite to check for and install missing packages. It's very elegant when you want to create a reproducible example or share a practicum with student in class, coworkers ... etc.
```
if (!require("tidyr")) install.packages("tidyr")
```

#1-Create the dataframe
```
Names <- c("Soliman,Omar","Mahmoud,Hussein","Ali,Hassan")
Omar <- data.frame(Names)
```

#2-Split the last and first name
```
separate(Omar,Names,c("Last","First"),sep=",")
```

#3-Create a new dataframe for containing 2 columns (Last and First) instead of one column (Last,First)
```
NewOmar <- data.frame(separate(Omar,Names,c("Last","First"),sep=","))
```

#4-Merging the first and last name
```
NewOmar$Names <- paste(NewOmar$First,NewOmar$Last)
```

#5-Replacing the old format (Last,First) with the new format (first last)
```
Omar$Names <- NewOmar$Names
```

#In step 4, you can directly write Omar$Names instead of NewOmar$Names

