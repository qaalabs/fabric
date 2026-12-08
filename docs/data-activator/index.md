# Use Activator in Fabric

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

## Step 2: Create an Activator

In this scenario, you're a data analyst for a shared bicycle service. You're responsible for monitoring bicycle stations across all available streets. Riders need both bicycles to hire and empty docks where they can return bicycles.

You want to create an alert that emails the operations team when a station on *Allington Street* has no empty docks, so the team can redistribute bicycles. For this lab, you'll send notifications to yourself rather than to an operations team.

!!! note
    - The Activator sample process generates some random data in the background.
    - The more complex your conditions and filters are, the more time it takes to trigger them.
    - If you don't see any data in the graph, wait a few minutes and refresh the page.
    - That said, you don't need to wait for the data to be displayed in the graphs to continue with the lab.

Create an Activator in the workspace you created:

1. On the menu bar on the left, select **Create**

    - In the *New* page, under the *Real-Time Intelligence* section, select **Activator**.

    !!! tip "If the **Create** option is not pinned to the sidebar, you need to select the ellipsis (…) option first."

    After a minute or so, a new activator will be created:

    !!! abstract ""
        ![Screenshot of the Activator Home screen.](../img/11-activator-home-screen.png)

2. Select the dropdown beside the current Activator name in the upper-left corner

    - Change the name to: `Bikes Management Activator`

    !!! abstract ""
        ![Screenshot of the renamed Activator.](../img/11-activator-reflex-home-screen.png)

3. Select **Try sample** and follow the guided prompts to enable the sample data.

    !!! tip "In a real production environment, you would connect your own data. However, for this lab, you use the sample data provided by Activator."

!!! success "Your Activator is now populated with sample objects, properties and rules."

## Step 3: Get familiar with the Activator home screen

Let's explore the eventstream data this sample is built on.

1. In the **Explorer** pane, scroll down and select the **Bicycle readings** stream.

    These events show real-time readings from bicycle stations, also called *bikepoints*, across all available streets, including the numbers of bicycles and empty docks.

2. Review the data in the **Event details** live table. Each data point contains information about incoming events. You might have to scroll to see it all.

    Find the following fields, which you'll use later in the lab:

    | Field | Meaning |
    | --- | --- |
    | **BikepointID** | Unique identifier for a bicycle station. Multiple readings can belong to the same station. |
    | **No_Bikes** | Number of bicycles available at the station. |
    | **No_Empty_Docks** | Number of empty docks available for returning bicycles. |
    | **Street** | Street where the station is located. |

    !!! abstract ""
        ![Screenshot of bicycle station event details.](../img/11-activator-event-details.png)

3. In the **Explorer** pane, select the **Station readings** object.

    - Notice that its events are grouped by **BikepointID**.
    - Objects use this identifier to associate incoming readings with the correct station, and expose properties that rules can monitor.

4. Under **No_Empty_Docks**, select the sample rule **No empty docks (Email)** or the corresponding Teams rule.

5. In the **Definition** pane, review how the rule works:

    - **Monitor** uses the **No_Empty_Docks** property from the incoming readings.
    - **Condition** checks whether the number of empty docks **Is less than** `1`.
    - **Property filter** shows any filters configured for the selected rule. The underlying sample contains stations across all available streets.
    - **Action** sends an email or Teams message, depending on the selected rule.

    !!! note "**No_Empty_Docks** less than `1` means there is nowhere to return a bicycle. **No_Bikes** less than `1` means there are no bicycles to hire. These are different operational problems."

    !!! abstract ""
        ![Screenshot of the sample no-empty-docks rule.](../img/11-activator-temperature-rule.png)

6. Select the action type that you prefer, verify that you are the recipient, and then select **Send me a test action**.

    - **Note:** In this lab environment, test messages are not delivered because the lab user accounts do not have email inboxes.
    - Sending the test action is sufficient to confirm that the Activator is configured correctly.

## Step 4: Create an object

The sample already includes station objects. For this lab, you'll create a separate object called *Bicycle stations* to practice assigning an identifier and selecting properties.

1. Select the **Bicycle readings** stream, and then select **New object** on the ribbon.

1. In the **Build object** pane to the right, enter the following values:
    - **Object name**: `Bicycle stations`
    - **Unique Identifier**: **BikepointID**
    - **Properties**: **No_Bikes**, **No_Empty_Docks**, **Street**

    !!! abstract ""
        ![Screenshot of the Bicycle stations Build object pane.](../img/11-activator-build-object.png)

1. Select **Create**.

In the **Explorer** pane, a new object called **Bicycle stations** has been added, containing readings for stations across all available streets. You'll apply a street filter in the rule.

## Step 5: Create a rule

Your rule should send an email when a station on **Allington Street** has **no empty docks**. You'll monitor the dock count, then add a property filter so that readings from other streets don't trigger the alert.

1. Select the **No_Empty_Docks** property within the *Bicycle stations* object and select **New rule** on the ribbon.

2. In the rule's **Definition** pane, enter the following values:
    - **Monitor**: **No_Empty_Docks**, without summarization
    - **Condition**: **Numeric state** > **Is less than**
    - **Value**: `1`
    - **Occurrence**: Every time the condition is met
    - **Action**: Send email

    !!! tip "If a **Create rule** pane appears first, enter the condition and email action there, then select **Create** (not **Create and Start**) to open the full definition."

3. Select **Save** (or **Create**, if shown).

4. Change the name to ***Allington Street - no empty docks*** by selecting the pencil icon next to the rule's name in the middle pane.

    !!! abstract ""
        ![Screenshot of the new no-empty-docks rule.](../img/11-activator-new-rule.png)

    !!! info "**Is less than** checks each reading's current state. Unlike **Decreases below**, it doesn't require a previous reading above the threshold."

## Step 6: Add a filter to the rule

So far you've defined the property and condition you want the rule to fire on, but the rule still applies to every street. You need to make sure it only fires for stations on **Allington Street**.

1. In the **Definition** pane, expand the **Property filter** section and select **Add filter** if needed.

2. Set **Attribute** to **Street**, **Operation** to **Is equal to**, and **Value** to `Allington Street`.

    - Use the value exactly as it appears in the incoming readings.
    - No other filter is needed: the street filter picks the stations, and the condition detects the lack of empty docks. Both must be true for the rule to fire.

    !!! abstract ""
        ![Screenshot of the Allington Street rule filter.](../img/11-activator-rule-filters.png)

## Step 7: Add an action to the rule

You're almost there! You just need to define what action you want to take when the rule fires. In this case, you want to send an email to the operations team.

1. In the **Action** section, enter the following values:
    - **Select action**: Send email
    - **To**: Your current user account only.
    - **Subject**: *Allington Street bicycle station has no empty docks*
    - **Headline**: *Redistribute bicycles to free up docks*
    - **Message**: *A station on Allington Street has no empty docks for bicycle returns. Please check the station and arrange redistribution.*
    - **Context**: Select **Street**, **No_Empty_Docks** and **No_Bikes**. Include **BikepointID** if it is available in the list, so the operations team can identify the station.

    !!! abstract ""
        ![Screenshot of the bicycle station email action.](../img/11-activator-define-action.png)

2. Select **Save**, then **Send me a test action**.

3. Select **Save and start**, or **Start** on the ribbon if the changes are already saved.

    You have now started your rule. It fires for each incoming reading where **No_Empty_Docks** is less than `1` and **Street** is **Allington Street**, so repeated qualifying readings can produce repeated alerts.

4. Select the rule's **History** tab to see any live activations.

    - If no qualifying readings arrive during the lab, the rule might not fire. That's expected - don't remove the filter or change the condition just to force an alert.

5. When you've finished observing the rule, select **Stop** on the ribbon.

!!! tip "Optional extension"
    Create a second rule on **No_Bikes** with **Is less than** `1` and the same street filter. Give it a distinct name and a message asking the operations team to replenish bicycles. This monitors bicycle availability rather than return capacity. Stop the rule when you're finished.

---

## Summary

In this exercise, you have created an Activator with an alert rule. You should now be familiar with the Activator interface and how to create objects, properties, and rules.

---
<small><b>Source:
https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/11-data-activator.html
</b></small>
