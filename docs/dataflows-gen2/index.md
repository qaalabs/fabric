# Create and use Dataflows (Gen2) in Microsoft Fabric

!!! info "For this lab, you will access the QA Platform and sign in using the credentials provided."

!!! warning "You must use an incognito or private browser window to avoid conflicts with any work or personal Microsoft accounts you may already be signed in to."


## Step 1: Create a workspace

Before working with data in Fabric, you need to create a workspace.

1. In the navigation pane on the left, select **Workspaces** (the icon looks similar to &#128455;).

2. Select **+ New workspace**, then create a workspace using the naming format below:

    - Start the name with `fab_workspace`
    - Add random numbers to make it unique (for example, `fab_workspace123`)
    - Leave all other options as the default values
    - Click **Apply**

3. When your new workspace opens, it should be empty:

    !!! abstract ""
        ![Empty workspace in Fabric.](../img/new-workspace.png)


## Step 2: Create a lakehouse

Now that you have a workspace, it's time to create a data lakehouse into which you'll ingest data.

1. On the menu bar on the left, select **Create**. In the *New* page, under the *Data Engineering* section, select **Lakehouse**.

    - Give it a name of your choice. For example: `fab_lakehouse`
    - Leave the **Lakehouse schemas** checkbox selected.

    !!! tip "If the **Create** option is not pinned to the sidebar, you need to select the ellipsis (…) option first."

    After a minute or so, a new empty lakehouse will be created.

    !!! abstract ""
        ![New lakehouse.](../img/new-lakehouse.png)

2. View the new lakehouse, and note that the **Lakehouse explorer** pane on the left enables you to browse tables and files in the lakehouse:

    - The **Tables** folder contains tables that you can query using SQL semantics. Tables in a Microsoft Fabric lakehouse are based on the open source *Delta Lake* file format, commonly used in Apache Spark.

    - The **Files** folder contains data files in the OneLake storage for the lakehouse that aren't associated with managed delta tables. You can also create shortcuts in this folder to reference data that is stored externally.

Currently, there are no tables or files in this lakehouse.


## Step 3: Create a Dataflow (Gen2) to ingest data

Now that you have a lakehouse, you need to ingest some data into it. One way to do this is to define a dataflow that encapsulates an *extract, transform, and load* (ETL) process.

1. In the home page for your lakehouse, select **Get data > New Dataflow Gen2**

    !!! abstract ""
        ![Lakehouse toolbar.](../img/lakehouse-toolbar.png)

    Click **Create**, and after a few seconds, the Power Query editor for your new dataflow opens as shown here:

    !!! abstract ""
        ![New dataflow.](../img/05-new-dataflow.png)

2. Select **Import from a Text/CSV file**, and create a new data source with the following settings:

    - **Link to file**: *Selected*
    - **File path or URL**: https://raw.githubusercontent.com/MicrosoftLearning/dp-data/main/orders.csv
    - **Connection**: Create new connection
    - **Connection Name**: *Specify a name* ~ e.g. orders
    - **data gateway**: (none)
    - **Authentication kind**: Anonymous

3. Select **Next** to preview the file data, and then **Create** the data source.

    The Power Query editor shows the data source and an initial set of query steps to format the data, as shown here:

    !!! abstract ""
        ![Query in the Power Query editor.](../img/05-power-query.png)


## Step 4: Transform the data using Power Query

You can now transform the data. In this lab we will add a column using a custom formula.

1. On the toolbar ribboni:

    - Select the **Add column** tab. 
    - Then select **Custom column** and create a new column.

    !!! abstract ""
        ![Power Query Add Column.](../img/05-power-query-add-column.png)

2. Do the following:

    - Set the *New column name* to: **MonthNo**
    - Set the *Data type* to: **Whole number**
    - Add this *Custom column formula*: `Date.Month([OrderDate])`

    !!! abstract ""
        ![Custom column in Power Query editor.](../img/05-custom-column.png)

3. Click **OK** to create the column. Notice how the step to add the custom column is added to the query.

    The resulting column is displayed in the data pane:

    !!! abstract ""
        ![Query with a custom column step.](../img/05-custom-column-added.png)

    !!! info
        - In the Query Settings pane on the right side, notice the **Applied Steps** include each transformation step.
        - At the bottom, you can also toggle the **Diagram view** button to turn on the Visual Diagram of the steps.

    !!! info
        Steps can be moved up or down, edited by selecting the gear icon, and you can select each step to see the transformations apply in the preview pane.

4. Check and confirm that the data type for the **OrderDate** column is set to **Date** and the data type for the newly created column **MonthNo** is set to **Whole Number**.

    !!! abstract ""
        ![OrderData column type.](../img/05-order-date-column.png)


## Step 5: Add data destination for Dataflow

The next step is to define a destination for your transformed data. This will be the lakehouse you created in Step 3.

1. On the toolbar ribbon, select the **Home** tab. Then in the **Query** section, choose **Add data destination**

    !!! abstract ""
        ![Add data destination.](../img/05-add-data-destination.png)

    !!! note
        If the **Add data destination** option is grayed out or a lakehouse destination is already shown in the query, your lakehouse has been automatically attached as the default destination because you created the dataflow from within the lakehouse.

        <mark>Delete the lakehouse in the bottom right hand corner before continuing.</mark>

2. Select **Lakehouse**.

3. In the **Connect to data destination** dialog box, use the existing connection credentials:

    !!! abstract ""
        ![Data destination configuration page.](../img/qa-05-dataflow-connection.png){ width="700" }

4. Select **Next** and in the list of available workspaces, find your workspace and select the lakehouse you created in it at the start of this exercise. 
    
    - Then specify a new table named **orders**:

    !!! abstract ""
        ![Data destination configuration page.](../img/05-data-destination-target.png)

5. Select **Next** and on the **Choose destination settings** page:

    - Disable the **Use automatic settings** option
    - Select **Append**
    - Then click **Save settings**.

    !!! abstract ""
        ![Data destination settings page.](../img/qa-05-destination-settings.png)

6. On the Menu bar, open **View** and select **Diagram view**. Notice the **Lakehouse** destination is indicated as an icon in the query in the Power Query editor.

    !!! abstract ""
        ![Query with a lakehouse destination.](../img/05-lakehouse-destination.png)

7. On the toolbar ribbon, select the **Home** tab. Then select **Save & run** and wait for the **Dataflow 1** dataflow to be created in your workspace.


## Step 6: Add a dataflow to a pipeline

You can include a dataflow as an activity in a pipeline. Pipelines are used to orchestrate data ingestion and processing activities, enabling you to combine dataflows with other kinds of operation in a single, scheduled process.

Pipelines can be created from your workspace by selecting: **+ New item** > **Pipeline**

!!! note "You now need to add the pipeline to your workspace."

1. From your Fabric-enabled workspace, select **+ New item > Pipeline**

    !!! tip "If you can't see **Pipeline** in the list, type `pipeline` into the search box at the top of the **New item** pane."

    - When prompted, create a new pipeline named: **Load data**

    Click **Create**, and the pipeline editor will open:

    !!! abstract ""
        ![Empty data pipeline.](../img/05-new-pipeline.png)

    !!! tip "If the Copy Data wizard opens automatically, you can just close it."

2. Select **Pipeline activity**, and add a **Dataflow** activity to the pipeline.

3. With the new **Dataflow1** activity selected:

    - On the **Settings** tab, in the **Dataflow** drop-down list, select **Dataflow1**
    - *This is the data flow you created previously*

    !!! abstract ""
        ![Pipeline with a dataflow activity.](../img/qa-05-dataflow-activity.png)

4. On the **Home** tab, save the pipeline using the :material-content-save: (Save) icon.

5. Use the :material-play: **Run** button to run the pipeline.

    - Wait for it to complete. It may take a few minutes.

    !!! abstract ""
        ![Pipeline with a dataflow that has completed successfully.](../img/qa-05-dataflow-pipeline-succeeded.png)

6. In the menu bar on the left edge, select your lakehouse.

7. In the **...** menu for **Tables**, select **refresh**. 

    Then expand **Tables** and select the **orders** table, which has been created by your dataflow.

    !!! abstract ""
        ![Table loaded by a dataflow.](../img/qa-05-loaded-table.png)

??? tip "Tip for Power Bi Desktop users:"
    - In Power BI Desktop, you can connect directly to the data transformations done with your dataflow by using the Power BI dataflows (Legacy) connector.
    - You can also make additional transformations, publish as a new dataset, and distribute with intended audience for specialised datasets.

    !!! abstract ""
        ![Power BI data source connectors](../img/05-pbid-dataflow-connectors.png){ width="350" }


## Step 7: Check the row count

You can use the SQL analytics endpoint to check how many rows your dataflow loaded into the **orders** table.

1. At the top-right of the Lakehouse page, select **Analyze data with** and choose **SQL analytics endpoint**.

    - Then wait a short time until the SQL analytics endpoint for your lakehouse opens in a visual interface from which you can query its tables.

2. Use the **New SQL query** button to open a new query editor, and enter the following SQL query:

    ```sql
    SELECT COUNT(*) AS row_count
    FROM dbo.orders;
    ```

3. Use the :material-play: **Run** button to run the query and view the result.

    !!! info "The source file `orders.csv` contains **542** rows."
        You set the data destination to **Append**, and the dataflow has run twice: once when you selected **Save & run**, and again when the pipeline ran. Each run adds another copy of the rows to the table, so you should see at least **1084** rows. If you ran the dataflow or pipeline more times, the count will be higher.

---

## Summary

In this exercise, you used a dataflow in Microsoft Fabric to extract, transform, and load data.

---
<small><b>Source:
https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/05-dataflows-gen2.html
</b></small>

