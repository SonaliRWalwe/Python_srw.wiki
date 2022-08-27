Welcome to the Python_srw wiki!

* What is the data source?
> where do i get it? 
> who can i reach to get the data from
> How dirty is the data? (Check unique values with df.nunique() for plausibility and cardinality) 
>> identify missing values
>> identify any outliers
>> check for overall plausibility and errors (e.g, typos)
>> identify highly correlated variables
>> identify variables with (nearly) no variance
>> identify variables with strange names or values
>> check variable classes (eg. characters vs factors)
>> remove/transform some variables (maybe your model does not like categorial variables)
>> rename some variables or values (especially interesting if large number)
>> check some overall pattern (statistical/ numerical summaries)
>> center/scale variables

* What is the file structure? 
> does it need to be reorganized? 
> what modifications need to be made? 

* How many files/sheets does the whole data set have?
> How are the columns related? 
> what are the common key? 


* Get an overview of each file in the dataset with df.info():
> How many columns are in a file?
> How many rows are in a file?
> What do the column names mean?
> What type of data do you have (e.g., numerical, categorical, time series, text, etc.)?