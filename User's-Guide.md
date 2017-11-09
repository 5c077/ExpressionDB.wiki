# Contents
1. [Formatting Input Data](https://github.com/5c077/ExpressionDB/wiki/User's-Guide#formatting-input-data)
2. [Deploying Your ExpressionDB](https://github.com/5c077/ExpressionDB/wiki/User's-Guide#deploying-your-expressiondb)
3. [Using ExpressionDB](https://github.com/5c077/ExpressionDB/wiki/User's-Guide#using-expressiondb)
4. [Known Issues](https://github.com/5c077/ExpressionDB/wiki/User's-Guide#known-issues)

# Formatting Input Data
![](https://user-images.githubusercontent.com/20480999/29190254-04952b0e-7ddf-11e7-8cff-1fcfe99337ee.png)
In most cases, very little is required to make a data file compatable with ExpressionDB. The data frame needs a ``gene`` column (white) of official HGNC gene symbols. The rest of the columns should be the quantified expression values for each sample (orange). If your data has replicates for each sample type, you should distinguish the replicates with numbers at the end of their names, as shown in the orange columns above. 
Once you've finished formatting your data, save it as a .csv file to the "data" folder that was included with the [ExpressionDB download](https://github.com/5c077/ExpressionDB). ![](https://user-images.githubusercontent.com/20480999/29191205-95644ef0-7de2-11e7-85d9-6d1bb5bc2e39.png)

Open RStudio. 
![](https://user-images.githubusercontent.com/20480999/29191904-e8df6e00-7de4-11e7-9212-b8c6507e86a9.png)
Once you've opened RStudio, press ``CTRL+SHIFT+H`` and navigate to the ExpressionDB-Master folder to set it as your working directory. 
![](https://user-images.githubusercontent.com/20480999/29191562-c9316410-7de3-11e7-8f92-cae81f82e604.png)
Press ``CTRL+O`` to open the ``global.R`` file included with the ExpressionDB download.
![](https://user-images.githubusercontent.com/20480999/29191763-5e715832-7de4-11e7-8e74-aa7fd78977e4.png)
![](https://user-images.githubusercontent.com/20480999/29192038-72af5302-7de5-11e7-96c5-3024105ad0e7.png)
We only have to edit a few lines of code before we can launch the app.
Put the name of your data file between the single quotes on line #26:
![](https://user-images.githubusercontent.com/20480999/29192437-0a713f6a-7de7-11e7-8742-c2b497ee3739.png)
Next, make sure you are using the correct annotation file (line #27). We have prepared annotation files for Human, Mouse, Rat, and Fruit Fly models. Annot files for more organisms may be added per user request.
![](https://user-images.githubusercontent.com/20480999/29192823-803d1e0c-7de8-11e7-96d5-959302122b07.png) 
Write-in the names of your quantification columns on line #47 just as they appear in your data frame (sans the numbers):
![](https://user-images.githubusercontent.com/20480999/29193250-0462dbd0-7dea-11e7-96f5-57f5a06778fc.png)
Change line #50 to contain the Names of your sample groups, just as you'd like them to appear in the app:
![](https://user-images.githubusercontent.com/20480999/29193337-71327f9a-7dea-11e7-9194-58917cee2cc3.png)
You're ready to launch your very own ExpressionDB. Click the green arrow pointing to "Run App" in the top right corner of the text editor window:
![](https://user-images.githubusercontent.com/20480999/29193678-f17fa866-7deb-11e7-93d0-1f7fdc203425.png)
Because ExpressionDB has been optimized to automatically calculate pair-wise ANOVAs between each tissue,  it may take a few moments to launch the app if this is your first time doing so. 
This will pay off later, since ExpressionDB saves these data in a lightweight .rds file format for quick access during every instance thereafter. 

## Things to remember:
* **This is important!** If you've launched ExpressionDB before, there will be two files generated within the `data/` folder in your app: `expr_db.rds` and `go_terms.rds`. If you want to change the data source files, you need to delete (or rename) these two files before re-running your app.
* These two files are intended to speed up performance when you're running the same dataset over and over. The preparation of the data -- especially the calculation of ANOVA values -- is time consuming when your dataset gets large (~ > 5,000 individual genes). By storing the data as a lookup table, it saves this calculation time.
* If you don't want to delete the .rds data files, just rename them; you can always re-use them by changing their names back to `expr_db.rds` and `go_terms.rds`.

# Deploying Your ExpressionDB
Because ExpressionDB is a ShinyApp, sharing it is simple. RStudio provides a number of different methods for deploying your app. The easiest is through [shinyapps.io](http://www.shinyapps.io/). 
There are a number of [tutorials](https://shiny.rstudio.com/articles/shinyapps.html) and [documentations](https://support.rstudio.com/hc/en-us/articles/221319028-How-do-I-deploy-Shiny-applications-to-Shiny-Server-) that already cover deploying a ShinyApp. ExpressionDB may also be deployed to external servers, like [AWS](https://www.r-bloggers.com/installing-rstudio-shiny-server-on-aws/).
 
**Advanced users** should see [further documentation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html) on AWS services.

# Using ExpressionDB
By default, the ``global.r`` file is set up to run a small subset of data downloaded from GTEx. However, the best way to sample ExpressionDB is by customizing the app with different curated data sources. 
Here are some example data sets for you to try.

* For all of these examples, open ```global.R``` and change lines 26-50 to contain the following code.
* Navigate to the directory containing the ExpressionDB files, and set the working directory to this location (```setwd('mydir')```)
* Launch the app by typing ```shiny::runApp()``` at the command line, or by clicking the **Run App** button in Rstudio at the top right of the ```global.R``` file.
* The first time the code will run, it will import all the data, calculate average expression across replicates, calculate ANOVAs, and merge to gene ontology terms. This data will be saved in R .rds files, so you only have to load the newly formatted data next time.
* However.. this means if you want to change the input files, you need to delete ```expr_db.rds``` and ```go_terms.rds``` from the ```data``` folder.


## Sample 1: Mouse Microarray Data
![](https://user-images.githubusercontent.com/20480999/29229863-1c1443e2-7ea6-11e7-9f2b-c988bc8e49c7.PNG)
This sample data is collected from micro array analysis. It features a ``gene`` column of unique HGNC gene symbols and quantification expression values for 3 different tissue types ADRG, AORT, BFAT, and 2 replicates each.     
``` 
# [1] User-specified options -----------------------------------------------
# ********************** CHANGE THESE LINES **********************
# specify the path to your custom .csv data frame. 'sample_data.csv' 
# is an example data frame with sample data and all of the required fields.
data_file = 'sample_data1_microarray_mouse.csv'
go_file = 'annot_expdb_mouseV4.csv'
data_dir = 'data/' # location where the data are stored

# column name w/i `data_file` to ID unique observations (typically a gene name/id, or transcript name/id)
data_unique_id = 'gene' # !! MUST CONTAIN UNIQUE VALUES

# column names to use to merge the expression data to the ontology.
# Can be the same column as data_unique_id
data_merge_id = 'gene' # column within `data_file` to link to `go_file`
go_merge_id = 'gene_id_go' # column within `go_file` to link to `data_file`

# column within `go_file` that contains gene descriptions
go_gene_descrip = 'gene_description' 

# column within `go_file` that contains gene ontology terms
ont_var = 'GO'

# Create lookup table for all the tissues in your samples
# List of tissues; add tissue names here. Example shown to match with sample_data.csv
# variable names of samples within your dataset
sample_vars = c('ADRG', 'AORT', 'BFAT')

# names you want displayed in the app. These must match the order of sample_vars.
sample_names = c('Adrenal Gland', 'Aorta', 'Brown Fat')
# ********************** end of stuff you need to change **********************
```

## Sample 2: GTEx data (The Pavlovian Subset)
![](https://user-images.githubusercontent.com/20480999/29229986-9f006196-7ea6-11e7-846d-c78b7aa94900.PNG)
```
# [1] User-specified options -----------------------------------------------
# ********************** CHANGE THESE LINES **********************
# specify the path to your custom .csv data frame. 'sample_data.csv' 
# is an example data frame with sample data and all of the required fields.
data_file = 'data/sample_data2_getx.csv'
go_file = 'annot_expdb_humanV4.csv'
data_dir = 'data/' # location where the data are stored

# column name w/i `data_file` to ID unique observations (typically a gene name/id, or transcript name/id)
data_unique_id = 'gene' # !! MUST CONTAIN UNIQUE VALUES

# column names to use to merge the expression data to the ontology.
# Can be the same column as data_unique_id
data_merge_id = 'gene' # column within `data_file` to link to `go_file`
go_merge_id = 'gene_id_go' # column within `go_file` to link to `data_file`

# column within `go_file` that contains gene descriptions
go_gene_descrip = 'gene_description' 

# column within `go_file` that contains gene ontology terms
ont_var = 'GO'

# Create lookup table for all the tissues in your samples
# List of tissues; add tissue names here. Example shown to match with sample_data.csv
# variable names of samples within your dataset
sample_vars = c('STOMACH', 'SALIVARY_GLAND')

# names you want displayed in the app. These must match the order of sample_vars.
sample_names = c('Stomach', 'Salivary Gland')
# ********************** end of stuff you need to change **********************
```

## Sample 3: MuscleDB data (Advanced Users)
![](https://user-images.githubusercontent.com/20480999/29234318-bfa0ab44-7ebb-11e7-8988-3d15e8b8079c.PNG)
Mouse expression of muscle tissues from [MuscleDB](www.muscledb.org).
These data are expressed at the transcript level, so will make ``data_unique_id = 'transcript'``. However, we will still need a 'gene' column containing the corresponding gene that each transcript encodes, because our annotations are still at the gene level. Notice also that these data are from mouse samples, so we will be trading out our ``annot_expdb_humanV3.csv`` file for the ``annot_expdb_mouseV3.csv`` file. 
Here is what the ```global.r``` file should look like for this data set:

```
# ********************** CHANGE THESE LINES **********************
# specify the path to your custom .csv data frame. 'sample_data.csv' 
# is an example data frame with sample data and all of the required fields.
data_file = 'sample_data3_muscledb.csv'
go_file = 'annot_expdb_mouseV4.csv'
data_dir = 'data/' # location where the data are stored

# column name w/i `data_file` to ID unique observations (typically a gene name/id, or transcript name/id)
data_unique_id = 'transcript' # !! MUST CONTAIN UNIQUE VALUES

# column names to use to merge the expression data to the ontology.
# Can be the same column as data_unique_id
data_merge_id = 'gene' # column within `data_file` to link to `go_file`
go_merge_id = 'gene_id_go' # column within `go_file` to link to `data_file`

# column within `go_file` that contains gene descriptions
go_gene_descrip = 'gene_description' 

# column within `go_file` that contains gene ontology terms
ont_var = 'GO'

# Create lookup table for all the tissues in your samples
# List of tissues; add tissue names here. Example shown to match with sample_data.csv
# variable names of samples within your dataset
sample_vars = c('AOR', 'ATR', 'LV', 'RV')

# names you want displayed in the app. These must match the order of sample_vars.
sample_names = c('total aorta', 'atria', 'left ventricle', 'right ventricle')
# ********************** end of stuff you need to change **********************
```
# Creating custom GO files
Creating ontology files for the ExpressionDB platform is a straightforward process. All data frames used to create the Gene Ontology (GO) data frame may be accessed via ftp://ftp.ncbi.nih.gov/gene/DATA/. We created the Human, Mouse, Rat, and Fruit Fly GO files by first linking their respective name space (UCSC, Ensembl, RefSeq, Uniprot, ect.) to official HGNC gene symbols. Linking data frames together is simple with the R package dplyr. To install dplyr, type install.packages('dplyr') into the RStudio command line. The only other requirement is that the data frames to be joined share a common vector (i.e. a namespace ID, or gene coordinate). If you save a data frame containing your list of gene or transcripts in namespace form (myData ← read.delim("RUM_output.txt","\t")) and another data frame containing that namespace paired with gene ontology (GO <- read.delim("RefSeq2GO.csv",",")) then you would enter the following command with dplyr (output <- dplyr::left_join(myData,GO, by = "RefSeq_ID")). Notice that the "by =" argument is the name of the column that the two data frames share. This column is the matching criteria that will match gene ontology to the the list of RefSeq IDs in the original output. Using this technique, a full size gene ontology data frame may be created, provided the data frames being joined share a common "matching criteria". Descriptive information in addition to GO may aligned using the methods described above. 
	
The creation of custom gene ontology data frames should be a natural process for **advanced users**, however, we acknowledge ExpressionDB's intended user base will likely not have extensive familiarity with dplyr and other data tools. In light of this, we will be taking requests should any user require a GO file for a model organism that we have not already implemented in ExpressionDB's initial release. All GO requests may be submitted as issues via https://github.com/5c077/ExpressionDB/issues.
# Known Issues
* **Heatmap export as .png does not work within RStudio:** If your ExpressionDB app is being "Run in Window" within RStudio, the heatmap export to a .png file will not work. This is due to an underlying [issue in the plotly R package](https://github.com/talgalili/heatmaply/issues/16). However, export works fine within Chrome; click the `Open in Browser` button to launch the App in Chrome, or click `Run External` when launching app within RStudio.

* **If your data are coming straight from Affymetrix**, be sure that there are no extra spaces at the end of the gene names in the 'gene' column. Otherwise your data will not align properly to the annotation file. You can correct this in excel by highlighting the 'gene' column in your input data file, and using "Find & Replace" remove the spaces in all character stings therein.  

* **If your data set is particularly large**, a shinyapps.io instance may not have sufficient memory to support all functions of ExpressionDB. For improved performance, we recommend a paid server through a web-client such as [AWS](https://www.r-bloggers.com/installing-rstudio-shiny-server-on-aws/). 

* **If ExpressionDB has updated any of the required packages for you**, be sure to restart your RStudio session before attempting to load your data.

* **If you have grouped your data by a specific variable or criteria**, be sure to ungroup the data before attempting to load it into your ExpressionDB. 

For example: 
```
dplyr::group_by(x)   #Grouping by some variable 'x' 
data = data %>% ungroup()  #Remove grouped format 
saveRDS(data, 'file.rds')  #Save data to remain ungrouped for improved data filtering
```