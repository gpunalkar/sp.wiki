There are a few steps we need to take before we can begin work on our Portal.  In this exercise, we will set up and prepare the development environment which we will use to build our portal in the following exercises.

Execute
Follow the below instructions to complete the exercise:

1.  Navigate to https://developer.servicenow.com/ and create an account

2.  Sign in to your account at https://developer.servicenow.com/

3.  Using the navigation, go to Manage > Instance

4.  Obtain a new Instance (preferably on the latest version called Kingston) - You will be given an admin username and password for the instance, don’t lose this (you can reset it if you get into trouble but its better to not lose it)

5.  Click the URL to open the Dev Instance (usually looks like [https://dev45863.service-now.com](https://dev45863.service-now.com))

6.  Using the username and password from Step 4, log in to the instance

7.  Once logged in, use the Filter Navigator to open System Update Sets > Local Update Sets

8.  You should see an Update Sets List View in the main frame of the interface. Click the New button at the top of the list

9.  Give the Update Set the name [SP] My First Portal and type a brief Description

10.  Click Submit and Make Current

11.  Verify that you see a notification confirming that the Update Set has been changed

12.  Click the Gear in the top right corner of ServiceNow, the hover text will read Settings 

13.  In the popup that appears, select the Developer tab

14.  Confirm that the Update Set displays your newly created Update Set

15.  Using the Filter Navigator, find and open Service Portal > Service Portal Home

- Note: The default Service Portal should open in a new window, resembling the one depicted above

- Note: If you are using an instance upgraded from an earlier version which does not have Service Portal installed, you may need to install the Service Portal for Enterprise Service Management plugin (com.glide.service-portal.esm)

Reflect
Did you notice that the "Manage > Instance" page shows your active instance after Step 4?

You can only have one developer instance at a time.  ServiceNow makes these instances available to us for free so we can practice, experiment, and build our skills.  But the instances aren't free for ServiceNow, so it is our job to use the instances responsibly to ensure ServiceNow can continue to provide the instances for free.

Did you notice the "Remaining Inactivity" text when you obtained a new instance after Step 4?

Your developer instance is not made to last forever.  ServiceNow has taken two steps to ensure they can provide as many free instances for our use as possible.  First, instances will fall asleep (or hibernate) when inactive for a period of time.  When you attempt to access a hibernating instance, it will have to 'wake up' first which can take a few minutes.  The second step is to reclaim unused instances after a set inactive period indicated by Remaining Inactivity.  If your instance is reclaimed, all work in it is lost.  So make sure to visit your developer instance periodically to keep it active.

Did you notice the list of Application Menus and Modules as you used the Filter Navigator in Step 7?

ServiceNow has many application menus and modules, so get comfortable with the Filter Navigator and Starring / Favoriting modules because you will use this a lot.  Feel free to explore some of the available applications.  Some are designed to support business processes while others are designed to support administration of ServiceNow.

Did you notice the "Show update set picker in header" toggle on step 13?

There are many different options when you open the Settings panel by clicking the Gear.  As a developer, one that I find helpful is the "Show update set picker in header".  This will make the Update Set picker more easily accessible by displaying it in the header.  Get comfortable verifying and changing your selected Update Set as you will do this often in ServiceNow development.

Comprehend
Why did we do this exercise?

This scenario helped you set up your development environment, got you used to some basic navigation in ServiceNow, and introduced you to the all important Update Set.  Usually, when developing on ServiceNow, you will have access to a Development (Dev), Test (Test), and Production (Prod) environment, also called a ServiceNow Instance.  You may also have other environments such as Stage, Sandbox, etc.  Generally, you will perform all development in Dev, verify the code works in Test, and migrate to the Production environment where the changes are live for the customer to use in their business processes.  ServiceNow uses Update Sets to migrate changes made in one instance to another.  For example, if you build a Service Portal in your Personal Developer instance using your created Update Set then you could export that update set, email it to me, and I could install it on my Personal Development instance.

Explore
1. Can you create another Update Set and switch between your two update sets?

2. Can you figure out how to release your current instance and obtain a new one? (Warning: you may not be able to get another instance right away)