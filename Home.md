This is the 3 series article demonstrating the end-to-end data engineering process on the Azure platform, using ADF, Azure Data Lake, DataBricks, Python and Spark technology. In this part 1, we will get introduced to the project requirement, and solution architecture designed for the project and the initial environment setup.

Please review the related articles in the series here:

End-to-end Azure data engineering project — Part 2: Using DataBricks to ingest and transform data https://medium.com/@patrick_nguyen_74695/5eb0746d1c6

End-to-end Azure data engineering project — Part 3: Data Visualization, and creating pipelines and scheduling using Azure Data Factory:


1. DataSource and Introduction
In this project, we will use the Formula One data from this page: http://ergast.com/mrd/. The data source is available through API JSON/XML format or downloaded CSV files. In another article, I will share how to use Azure Data Factory to read the data from Rest API (JSON) by using REST Connector and Write to Azure SQL/DataLake. In this article, we will manually import CSV files into Azure DataLake raw containers because we will focus more on using DataBricks to ingest and transform data and then present data through the presentation layer. You can check out the ER diagram of source data here:


2. Project Requirement
Data Ingestion: Ingest all 8 files into the Azure Data Lake to be stored in columnar format (ex: Parquet). Ingested data must have schema applied. Ingested data must have audit columns (ingestion date). Ingestion logic must be able to handle the incremental load.
Data Transformation: Create new transformed tables/columns for reporting and analytics purposes. Transformed tables must have audit columns.
Reporting Requirements: Driver Standings and Team Standings, Dominant Drivers and Dominant Teams. Visualize the data.
Scheduling Requirements: scheduled to run every Sunday at 10 pm. Ability to monitor pipelines. Ability to re-run failed pipelines. Ability to set up alerts on failures.
3. Solution Architecture
The end-to-end architecture for this project is below: raw data will be imported manually from Ergast CSV files into ADLS Raw containers. Then Databricks will be used to perform data ingestion to ADLS Ingested Layer, and transformation to the ADLS presentation layer. Later data will be analyzed and visualized through Databricks and Power BI. Azure Data Factory will be an orchestration tool to monitor and schedule the pipeline. On the Databricks website, 3 different layers processed through DataBricks notebooks are described as Bronze (where raw data is loaded), Silver (where data is filtered and cleaned), and Gold (where data is transformed through business logic).


Our solution architecture is based on Microsoft's recommended architecture for Azure Databricks Modern Analytics Architecture:


https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/azure-databricks-modern-analytics-architecture
Similar Databricks workflow can be found on the Databricks website:


https://www.databricks.com/blog/2020/03/06/connect-90-data-sources-to-your-data-lake-with-azure-databricks-and-azure-data-factory.html
4. Setup the Azure DataLake and DataBricks
How to do the initial creation of Azure storage and Databricks is not the focus of this article. You can go ahead and create Azure storage and Databrick workspace. Make sure you enable ADSL Gen 2 and create 3 containers as in the picture, corresponding to 3 layers of the Databricks data pipeline model: Bronze, Silver and Gold. Also, upload the CSV files that we downloaded earlier to the raw container.


Next, create DataBricks service on Azure and standard cluster, and a notebook to set up credentials to Azure data lake. There are several methods to grant access for Databricks to Azure DataLake: Access Keys, SAS Token, Credential Passthrough, and Utility Catalog. In this demo, I will use the Service Principal and then mount DataBrick DBFS to Azure Data Lake. If you aren’t familiar with this step, you can go through the documentation here: https://docs.databricks.com/storage/azure-storage.html and https://learn.microsoft.com/en-us/azure/databricks/getting-started/connect-to-azure-storage. I may have another article talking about different access methods (pros and cons) later. After you mount ADSL to DBFS, ensure to run to display the top records of circuits.csv that you just copied to raw container. You should be able to access the file and extract the records below.

display(spark.read.csv("/mnt/formula1datalake133/raw/circuits.csv"))

Also, you can browse DBFS to review the folder structure which is similar to Azure Data Lake storage created earlier:


If you’re not able to set up Service Principal and DataBricks mount because your account doesn’t have those features (student account and company account cannot access Active Directory to set up Service Principal), feel free to use simpler methods like Access Key or SAS Token, and cluster scoped authentication instead. Make sure to use the abfss file path to access ADSL files: abfss://raw@{your-storage-account-name}.dfs.core.windows/net. Comment or message me if want to know more about how to set up Service Principal and Databricks mount, I will write a step-by-step instructions in another article.

We’re all set for the Part 2 which we will use Databricks to do data ingestion and transformation.