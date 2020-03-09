Welcome to the ETL-with-Talend wiki!

**Introduction:**

Talend is an opensource tool for data integration and often used to Extract-Transform-Load operations of raw data.

**Dataset:**

We have two files- 
1. A product data set that contains the columns: Product_ID, Product_name, and Sales_Rating
2. Product lookup dataset with columns: Product_ID and Total Expenditure

**Tasks/Goals set for the Target dataset:**

1. Join the two datasets on the common field and sent these rows to a target file "Pass"
2. The rows that don't have a common field from the other dataset, need to be saved as inner join rejects and sent to  different target file "Rejects"
3. Create a new column "Category" that filters out thee rows based on sales ratings: if value > 7 rate "Good" else "Bad"
4. Carry out data cleaning during the mapping function that replaces strings having "_" with " "

The product data set can be found [here](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/products.csv)

The product lookup data set can be found [here](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/lookup.csv)

Step 1: Read the raw source products.csv into Talend using Metadata->File Delimited -> Create file delimited->tFileInputDelimited -> Fill the form according to the file format and also give the location of the source file 

Now filling the Components section we get:

![](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/products%20file.PNG)

Do the same for lookup.csv:

![](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/lookup%20file.PNG)

Step 2: Mapping the two datasets into one using inner join into one target file and sending the rejects into another, creating a new category based on the given condition and cleaning the data

The mapping part looks like this:

![](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/mapping.PNG)

Step 4: The target file with Inner Join "Pass" :

![](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/product%20pass%20output.PNG)

Step 5: The target file with inner join "Rejects":

![](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/reject%20output.PNG)

Step 6: To get an overview od the whole job, take a look at the design:

![](https://github.com/Maseerah-Muradabadi/ETL-with-Talend/blob/master/final%20output.PNG)


**References:**

1. community.talend.com
2. www.edureka.com
