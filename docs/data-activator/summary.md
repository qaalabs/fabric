# Use Activator in Fabric

Activator in Microsoft Fabric takes action based on what's happening in your data. An Activator lets you monitor your data and create rules to react to your data changes.

This lab takes approximately **30** minutes to complete.

!!! info "For this lab you need to navigate to QA Platform and login using the credentials provided"

!!! warning "It is important that you use an incognito/private mode browser tab and not your work or personal Microsoft login"

## Scenario

In this scenario, you're a data analyst for a shared bicycle service. You're responsible for monitoring bicycle stations across all available streets. Riders need both bicycles to hire and empty docks where they can return bicycles. You want to create an alert that emails the operations team when a station on Allington Street has no empty docks, so the team can redistribute bicycles. The Activator sample already contains similar rules, so you'll explore a sample rule, then create your own object and a street-specific alert.

## Overview

### Step 1: Access Microsoft Fabric

- In this lab, you will access Microsoft Fabric using a temporary lab account provided by the QA Platform.

### Step 2: Create a workspace

- Before working with data in Fabric, you need to create a workspace.

### Step 3: Create an Activator

- Next, create an Activator in the workspace you created.

### Step 4: Get familiar with the Activator home screen

- Explore the bicycle station readings this sample is built on, and review a sample rule.

### Step 5: Create an object

- Create a new object called *Bicycle stations*.

### Step 6: Create a rule

- Create an alert rule that fires when a bicycle station has no empty docks.

### Step 7: Add a filter to the rule

- Add a filter so the rule only applies to stations on Allington Street.

### Step 8: Add an action to the rule

- Add an action to send an email to the operations team.

---

## Clean up resources

In this exercise, you have created an Activator with an alert rule. You should now be familiar with the Activator interface and how to create objects, properties, and rules.

If you've finished exploring your Activator, you can delete the workspace you created for this exercise.

<small><b>Source:
https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/11-data-activator.html
</b></small>





