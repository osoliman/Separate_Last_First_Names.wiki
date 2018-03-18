#Welcome to the Separate_Last_First_Names wiki!

#If you've a dataset in which first and last names are concatenated and you want to split them, here's the solution.

#Create the dataframe
```
Names <- c("Soliman,Omar","Mahmoud,Hussein","Ali,Hassan")
Omar <- data.frame(Names)
```

#Split the last and first name
```
separate(Omar,Names,c("Last","First"),sep=",")
```

#Create a new dataframe for containing 2 columns (Last and First) instead of one column (Last,First)
```
NewOmar <- data.frame(separate(Omar,Names,c("Last","First"),sep=","))
```

#Merging the first and last name
```
NewOmar$Names <- paste(NewOmar$First,NewOmar$Last)
```

#Replacing the old format (Last,First) with the new format (first last)
```
Omar$Names <- NewOmar$Names
```

