Making your own database with ExpressionDB is simple, as we will see first hand in this brief tutorial.  Using the “sample_data.csv” file provided with the package you downloaded from Github, or by , you can didactically go through the motions. This way, you will know exactly what to do once you have generated your own data and statistics.
## Step 1: The_DF
We’ll start by formatting your data frame to contain all of the required information and fields.
For the purposes of this tutorial, we will use a [sample data](https://www.gtexportal.org/home/datasets) set that is free for download from the GTEx consortium (highlighted in picture below).
![](https://user-images.githubusercontent.com/20480999/28678348-c37ac2d4-72b5-11e7-9aa3-0777f1ee8fda.PNG)
For convenience, we have also prepared a "trimmed version of these sample GTEx data that can be found [here](https://github.com/5c077/ExpressionDB/tree/master/GTEx_example). These GTEx data will serve as a starting point to formatting our input data frame, as it is representative of a large RNAseq data set distributed within a database/consortium, or returned from a next-gen sequencing core.  This file may be visualised and manipulated in Excel, Libre Calc, or any other spreadsheet of your choice.

Before we begin, it should also be noted that the [sample_data.csv](https://github.com/5c077/ExpressionDB/blob/master/sample_data.csv.tar.gz) file included with the [ExpressionDB Download](https://github.com/5c077/ExpressionDB) is an example of an input file that has been formatted to completion (pictured below). The user may skip ahead to the latter sections of this tutorial if they are already comfortable formatting their own data. Otherwise, this phase of the tutorial describing how to format a data frame is strongly encouraged.
![](https://user-images.githubusercontent.com/20480999/28679490-fb81f118-72b8-11e7-85a7-c2f8deed861c.PNG)
The first vector is the "transcript" column. Just as the name implies, this will be the vector that stores all of the namespace identifiers for every transcript (or gene) in your data set. In this tutorial we will be working within the Ensembl namespace, simply because it is already included with the sample data we downloaded from GTEx. 

TIP: Every time you convert a namespace (say LocusLink ---> RefSeq) you risk losing some of the transcript/gene identifiers in the process, as conversion tables, the likes of which may be found on the [UCSC annotation database](http://hgdownload.soe.ucsc.edu/goldenPath/mm10/database/) or the [Ensembl Biomart](http://www.ensembl.org/biomart/martview/8a9a3c5f899e7123d9563e7db26af7f0), are not always guaranteed to be 100% compliant with other namespaces. It may be most helpful to think of this paradigm as the transcripts/genes getting "lost in translation". This is why it is usually best to format your data in the fewest number of steps, if not to simply reduce the amount of labour (c'mon, life is hard enough as it is).
fter a brief look at this dataframe you may realise it is bereft of gene ontology (GO) terms. There are many ways to remedy this, however, namespace ID to GO association tables are most commonly used due to their straightforward approach. We have already gathered the tables for human, mouse, rat, and fruitfly genes that may be found [here](https://github.com/5c077/ExpressionDB/tree/master/GTEx_example/go_tables), however, many more options exist and can be downloaded from the [name space's respective website](http://www.ensembl.org/biomart/martview/8a9a3c5f899e7123d9563e7db26af7f0).

As you may remember from [Getting Started](https://github.com/5c077/ExpressionDB/wiki/Getting-Started), we had you install RStudio and a bundle of different packages for it. Well, it's no coincidence that we are going to put these tools to good use in order to append these GO terms to our data frame. 

## Step 2: global.r
Before proceeding, be sure to set your R session's 'working directory' to the folder containing all of the ExpressionDB files (Ctrl+Shift+H).

Open the "global.r" file in RStudio. Notice our sample_data file is spelled out between quotes on line 24 (pictured below). This is where you should write the name of your own data file once you have created it.

## Step 3: ui.r
Last (but not least), we're going to personalise the user interface. This is the main menu your users will see and interact with.

Open the ui.r file in RStudio. Between the quotes on lines 75 & 224, type the name that you want to give your database, exactly as you would spell it.

## Step 4: Deploying Your App
If you have not already done so, you can create an account with [ShinyApps.io](https://www.shinyapps.io/). This will allow you to host your new database live, deploying it directly from your RStudio session.

That's it! If you followed every step, your new app should look something like [this](https://5c077.shinyapps.io/DemoDB/).

Please, feel free to [contact us](https://github.com/5c077/ExpressionDB/issues). Let us know how we could make this resource even better.