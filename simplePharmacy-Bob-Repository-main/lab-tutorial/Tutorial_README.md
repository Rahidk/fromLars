# Tutorial: How to modernize a Java Enterprise Application


# About the application
The application simple-pharmacy is a Java Enterprise application that runs on WebSphere Application Server Traditional on Java 8.  

![](./images/simplePharmacy_tWAS.png)

**Challenge:**

The application should be modernized to Liberty with Java 17/21 and Angular or React.

**Steps To Do:**

The application should be modernized in several steps:
- Step 1: Analyze the application for target WebSphere Liberty
    - Tools: Application Modernization Accelerator (AMA)
- Step 2: Test the application on Liberty as is
- Step 3: Modernize to WebSphere Liberty 
    - Tools: AMA Dev Tools and IBM Bob
- Step 4: Modernize to Java 17 and update the framework from Struts to Angular or React.
    - Tools: AMA Dev Tools and IBM Bob

**What has already been done:**

The application running on WAS Traditional has been scanned using the AMA Discovery Tool. The resulting data collection as well as the migration plan have been provided.


**Provided assets:**
- simple-pharmacy-twas-j8-struts-V2.zip
    - contains the Java project 
    - contains the AMA sub-folder with the data collection and migration plan

    
# Initial setup:
Install Bob including requirements like SDKMAN (for Linux) 

 
## Create a software repository
        mkdir ~/software/bob-lab
Copy the following files into the software repository:
- simple-pharmacy-twas-j8-struts-V2.zip

## Install Java 8
This step is only required if you did not install Java 8 before.

Insructions for Linux:

    cd ~/software/bob-lab
    wget https://github.com/ibmruntimes/semeru8-binaries/releases/download/jdk8u482-b08_openj9-0.57.0/ibm-semeru-open-8-jdk-1.8.0.482.b08_0.57.0-1.x86_64.rpm
    sudo rpm -i ibm-semeru-open-8-jdk-1.8.0.482.b08_0.57.0-1.x86_64.rpm

Hint: Use “sudo rpm -e ibm-semeru-open-8-jdk” to uninstall the package later if needed

For other Operating systems, you can download the package from:
https://developer.ibm.com/languages/java/semeru-runtimes/downloads/
or use another Java 8 JDK like Eclipse Temurin
https://adoptium.net/temurin/releases/?version=8&os=any&arch=any.


Verify that the JDK has been installed

    ls -lrt /usr/lib/jvm/

To set the Java version to Java 8, use the command:
(You might have to adjust the path to the binaries.)

    #export JAVA_HOME=/usr/lib/jvm/ibm-semeru-open-8-jdk/


## Download the repository content:

Download the project from https://github.ibm.com/Lars-Besselmann/simplePharmacy-Bob-Repository/blob/main/source-projects/simple-pharmacy-twas-j8-struts-V2.zip
or https://github.ibm.com/Lars-Besselmann/simplePharmacy-Bob-Repository/archive/refs/heads/main.zip

The projects are stored in the folder **source-projects**.

## Create a working directory and project folder
    
Create a project folder and add the simple-pharmacy application

    mkdir ~/work
    mkdir ~/work/project
    cd ~/work/project
    unzip ~/software/bob-lab/simple-pharmacy-twas-j8-struts-V2.zip 
    cd simple-pharmacy-twas-j8-struts-V2/

Review what has been extracted:
- In the **ama** directory you can find the data collection, the migration plan and the exported reports.
- In the **was_dependency** directory, you can find the WebSphere library the application depends on.
- In the **src** directory you can find the application source

## Initialize the project

**Install necessary WAS libraries for tWAS**

    mvn install:install-file -Dfile=./was_dependency/was_public.jar -DpomFile=./was_dependency/was_public-9.0.0.pom

Make sure that the application can be built successfully.

    mvn clean package
    ls -lrt target/*.war

The created war in the target directory should be current


Create a git repository

    git config --global user.name "John Doe"
    git config --global user.email johndoe@example.com
    git add .
    git commit -a -m "Initial project"

# Step 1: Analyze the application for target WebSphere Liberty 
Tools: Application Modernization Accelerator (AMA)

It is assumed that you have already installed AMA. 
Otherwise either install AMA as documented in the appendix or continue with step **Step 1b**.

## Start AMA and create a workspace
If not already started, start AMA via the command:
    
    cd ~/application-modernization-accelerator-local-4.5.2/
    ./launch.sh
Select the option **(5) Start Application Modernization Accelerator)**

Open a browser window and access AMA via the URL **https://localhost:443**

![](./images/AMA_Initial_Screen.png)

Click on the button **Create workspace** and enter **tWAS**, then click on **Create**.

![](./images/AMA_Workspace_tWAS.png)

Click on the button **Upload results**, then select the data collection file **Dmgr01.zip** from the project **ama** folder:

![](./images/AMA_Upload_Results_1.png)
![](./images/AMA_Upload_Results_2.png)

Select **Liberty** as destination and click on **Confirm**.

![](./images/AMA_Upload_Results_3.png)

The **Visualization** panel shows that 3 applications have been detected and one of them (WebSphereBank) has a depdendency to a database called BANKDB. 

![](./images/AMA_Visualization.png)

As this is a simple workspace with only three applications, the visualization does not give you a lot of insight. A typical workspace would look more like this:

![](./images/AMA_Visualization_SampleData.png)

As you can see in the screenshot above, the visualization provides insight which applications share the same database or queue which helps to shape your migration strategy.

Switch to the **Assessment** panel 

![](./images/AMA_Assessment_workspace.png)

As you can see, there estimated development effort to mdoernize those applications to Liberty with Java 8 is 15.5 days. 
Take a look at the three listed applications:
- modresorts is considered simple:
    - It has no issues and therefore has no development efforts
    - It should run without any change on Liberty
- simple-pharmacy is considered moderate:
    - It has 2 issues that need to be fixed to make it work on Liberty
    - The issues can be fixed partially automated
    - The estimated effort is 1.5 days for an experienced developer.
- WebSphereBank is considered complex:
    - It has 3 issues which need to be fixed manually. 
    - The estimated effort is 14.5 days for an experienced developer.

Click on **simple-pharmacy** application to see what needs to be changed. 

![](./images/AMA_Assessment_simplePharmacy_1.png)

Click on **Complexity score** on the left or scroll down and you can see more details about the two issues. You must pen the twisty to see the details.

![](./images/AMA_Assessment_simplePharmacy_2.png)

Click on **Required code changes** on the left or scroll further down and you can see the recipe to fix one of the issues.

![](./images/AMA_Assessment_simplePharmacy_3.png)

Click on **Issues** on the left or scroll further down and you can see the estimated efforts in more details.

![](./images/AMA_Assessment_simplePharmacy_4.png)

In the three reports (Inventory report, Technology report and Analysis report) on the left, you can get more details about the application and how to fix it.

Finally scroll up to the top and click on **View migration plan** to see the migration plan.

![](./images/AMA_Assessment_simplePharmacy_1.png)

The migration plan will include the shown deployment artifatcs like server.xml or Containerfile but also the reports the the application. 

![](./images/AMA_Assessment_simplePharmacy_MigrationPlan_Panel.png)


Click on **Download** to download the migration plan.
It will likely be stored under Downloads and has a name like **simple-pharmacy_war.ear_migrationPlan.zip**.

You could also export the reports to share them with your developers.
![](./images/AMA_Export_Reports.png)


# Step 1b: Analyze the application for target WebSphere Liberty 
This step only needs to be done if you do not have AMA installed.

Open the archive with the reports exported from AMA and take a look at the **Analysis report**.

    cd ~/work/project/simple-pharmacy-twas-j8-struts-V2/ama
    mkdir temp
    cd temp
    unzip ../tWAS_websphereLiberty_java8_ee7_report.zip 

Switch to the subfolder **tWAS/details/applications/simple-pharmacy_war.ear**
and you can find the HTML reports. In a browser, open the html file with the analysis report. You can see the issues that have been detected. 

![](./images/AMA_Assessment_simplePharmacy_MigrationPlan_Report.png)

Scroll down and you can see the details for the different issues like for example:

![](./images/AMA_Assessment_simplePharmacy_MigrationPlan_Report2.png)

To see the estimated development efforts related to the issues, take a look at the pdf file in the same directory. There are additional reports available for the other applications and for the whole workspace.

Freel free to remove the temp folder with the extracted migration plan.

# Step 2: Test the application on Liberty as is:
Before modernizing the application, let's test if the application as is could run on Liberty.

Switch to the work directory and create a temp directory for Liberty.
    
    mkdir ~/work/temp
    cd ~/work/temp

Download Liberty and extract it

    wget https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/wasdev/downloads/wlp/25.0.0.12/wlp-webProfile7-25.0.0.12.zip
    unzip wlp-webProfile7-25.0.0.12.zip

Create a Liberty instance and install the simple-pharmacy application into that instance

    cd ~/work/temp
    wlp/bin/server create defaultServer
    cp ../project/simple-pharmacy-twas-j8-struts-V2/target/simple-pharmacy.war wlp/usr/servers/defaultServer/dropins/

Set the JDK to Java 8 and start Liberty

    export JAVA_HOME=export JAVA_HOME=/usr/lib/jvm/ibm-semeru-open-8-jdk
    wlp/bin/server run defaultServer

You should see that the application has been started and is available at port port 9080
**[AUDIT   ] CWWKT0016I: Web application available (default_host): http://localhost:9080/simple-pharmacy/**

![](./images/Liberty_Test_simplePharmacy_AsIs.png)

You should see a struts error like 

    [err] ERROR StatusLogger Log4j2 could not find a logging implementation. Please add log4j-core to the classpath. Using SimpleLogger to log to the console...

Open a browser and access the application at the URL **http://localhost:9080/simple-pharmacy/index.jsp**

The application overall looks good.

![](./images/simplePharmacy_Dashboard.png)


But if you click on the **Logout** button on the top right, the application throws an error.

![](./images/simplePharmacy_LogoutError.png)

This error is likely related to the issue reported by AMA regarding WSSecurityHelper

![](./images/AMA_Assessment_simplePharmacy_MigrationPlan_Report2.png)

You will fix this in the next part of the lab.

In the browser click on the back button and navigate to the *Medicine** view

![](./images/simplePharmacy_medicine-view.png)

In the list, click on the **View** button and you should see an error

![](./images/simplePharmacy_medicine-view_Error.png)

This error is not related to the modernization to Liberty, therefre it was not flagged.
You will fix this in the next part of the lab.

In the termin window where you started Liberty, press CTRL-C to stop the server.


# Step 3: Modernize to WebSphere Liberty 
Now you will use AMA Dev Tools and IBM Bob to do the code changes. AMA Dev Tools will just be used to demonstrate what AMA Dev Tools could do and where IBM Bob is required. 

If not already done, downlad and install the Liberty Tools Extension.
Download the Liberty Tools Extension for VS-Code as vsix file via wget command (for Windows, you need to use PowerShell)

    wget https://Open-Liberty.gallery.vsassets.io/_apis/public/gallery/publisher/Open-Liberty/extension/liberty-dev-vscode-ext/latest/assetbyname/Microsoft.VisualStudio.Services.VSIXPackage -O Open-Liberty.liberty-dev-vscode-ext.vsix

Also download the AMA Dev Tools Extension for VS-Code as vsix file via wget command (for Windows, you need to use PowerShell)

    wget https://ibm.gallery.vsassets.io/_apis/public/gallery/publisher/ibm/extension/ama-dev-tools/latest/assetbyname/Microsoft.VisualStudio.Services.VSIXPackage -O ibm.ama-dev-tools.vsix

Switch to the project directory and start IBM Bob

    cd ~/work/project/simple-pharmacy-twas-j8-struts-V2/
    bobide . &

Install the two extensions from the Extensions panel by clicking on the three dots and selecting **Install from VSIX**

![](./images/Bob_Install_Extensions.png)

Finally you should see both in the list of installed extensions

![](./images/Bob_InstalledExtensions.png)

## Step 3.1: Modernize to WebSphere Liberty using AMA Dev Tools
In the section we will outline how AMA Dev Tools can help with the modernization to Liberty but we will not perform the modernization as the AMA Dev Tools can only help partly.

Switch to the **Explorer**, right-click on **src** and select **Moernize Java Applications > Modernize to Liberty**

![](./images/AMA_DevTools_ModernizeJavaApps.png)

Click on **Upload migration plan**

![](./images/AMA_DevTools_Upload_Migrationplan.png)

Select the migration plan from the **ama**directory.

![](./images/AMA_DevTools_Upload_Migrationplan2.png)

Keep the **server.xml** file selected and click on **Proceed**.

![](./images/AMA_DevTools_Upload_Migrationplan3.png)

AMA Dev Tools display the issues and for which of them automated fixes exist.

![](./images/AMA_DevTools_AutomatedFixes.png)

As you can see, there is an automated fix for the **WSSecurityHelper** available.
So you could click on the button **Run automated fixes** to download the recipe and apply the automated fix. (Do not perform the step as we will fix the issues later using IBM Bob)
Click on **Self-directed fixes**. As you can see, there is no automated fix available.

![](./images/AMA_DevTools_SelfDirectedFixes.png)

Click on the issue related to **WebSphere Servlet API** and you can get more details about the issue including document links and a link to the source code. By default you would not have to read through the documentation how to fix it. But there is an indication that there seems to be a fix in watsonx Code Assistant (and therefore also in IBM Bob.)

![](./images/AMA_DevTools_SelfDirectedFixes2.png)

You should now have a good understanding what the AMA Dev Tools provide.
So close the modernization panel.  

As we now want to use IBM Bob to fix the issues, we want to revert to the status before using the AMA Dev Tools.Therefore discard the change for server.xml via git or delete the file directly in the file system.

![](./images/AMA_DevTools_Delete_server.xml.png)


## Step 3.2: Modernize to WebSphere Liberty using IBM Bob
In the Bob IDE, you should be back on the main screen which should look like this:

![](./images/Bob_Intro_Screen.png)

IBM Bob allows you to control what should be done automatically and where a permission is required. To get a good experience, you should set some level of auto-approval.
In minimum you should allow Bob to read files, maybe even more as shown in the screenshot.

![](./images/Bob_AutoApproval.png)

The Java Modernization workflow consists of mainly three steps.
- Analyze
- Upgrade
- Validate

![](./images/Bob_JavaModernization_Info.png)

Start the workflow by clicking on the arrow right to **Java modernization**.

HINT: If you do not see the **Java modernization** button, click on the **+** at the top to open a new task or enter in the chat window the following command: **/start_java_modernization**

IBM Bob will start to analyze the project

![](./images/Bob_JavaModernization_Analyze.png)

Disable GitFlow to avoid the creation of a new branch, then select **Liberty Replatforming**
and click on **Proceed**.

![](./images/Bob_JavaModernization_Replatform01.png)

IBM Bob will ask for the migration plan, so provide the one from the ama directory and select **Analyze Liberty Migration**.

![](./images/Bob_JavaModernization_Replatform02.png)

IBM Bob created a ToDo list based on the migration plan and analyzed the migration plan. Allow IBM Bob to execute the recipes.

![](./images/Bob_JavaModernization_Replatform03.png)

The next step is to do agentic upgrades which includes fixing issues where no recipes was available for.

![](./images/Bob_JavaModernization_Replatform04.png)

IBM Bob wants to modify the code to replace the ResponseUtil function. Thisis to resolve the **WebSphere Servlet APIs** issue where AMA did not have a solution for.

![](./images/Bob_JavaModernization_Replatform05.png)

Approve the requested changes as well as the run of the maven build command. 

IBM Bob completed the task and summarizes the performed steps.

![](./images/Bob_JavaModernization_Replatform06.png)

Click on **Complete Subtask and Return**.

IBM Bob generates documentation like a Mermaid Diagram with the performed changes.

![](./images/Bob_JavaModernization_Replatform07.png)
![](./images/Bob_JavaModernization_Replatform08.png)

Take a look at the git repository to understand the details which changes have been performed.

![](./images/Bob_JavaModernization_Replatform09.png)

Allow IBM Bob to deploy the application.

![](./images/Bob_JavaModernization_Replatform10.png)

Then approve the different steps of the proposed ToDo list.

![](./images/Bob_JavaModernization_Replatform11.png)

IBM Bob will verify that no conflicting Liberty is running and then start the Liberty server using the maven plugin. IBM Bob will then check the logs for any issues.

IBM Bob found a critical issue and identifies that the issue is related to mismatch betwen the Java version used to compile the code and the Java version supported by Struts.
To resolve the issue, IBM Bob will stop the Liberty server, compile the code with Java 8, adjust the pom.xml and then test again.

![](./images/Bob_JavaModernization_Replatform12.png)

For this, IBM Bob will look for an appropriate JDK and will use it if permitted.

![](./images/Bob_JavaModernization_Replatform13.png)

After the successful build, IBM Bob will test on Liberty again.

![](./images/Bob_JavaModernization_Replatform14.png)

IBM Bob resolves aditional issues

![](./images/Bob_JavaModernization_Replatform15.png)

Until finally the server starts without critical issues.

![](./images/Bob_JavaModernization_Replatform16.png)

Then IBM Bob tests the endpoints.

![](./images/Bob_JavaModernization_Replatform17.png)

Finally IBM Bob provides summary that can also be exported as markdown file

![](./images/Bob_JavaModernization_Replatform18.png)

![](./images/Bob_JavaModernization_Replatform19.png)

Verify the application on your own by clicking on one of the links.

![](./images/Bob_JavaModernization_Replatform20.png)

Test the Dashboard.

![](./images/Bob_JavaModernization_Replatform21.png)

Test the Logout button.

![](./images/Bob_JavaModernization_Replatform22.png)

Finally click on Medicine and then on View

![](./images/Bob_JavaModernization_Replatform23.png)

As you can see the issues is still there.

![](./images/Bob_JavaModernization_Replatform24.png)

So ask IBM Bob to fix the issue by selecting the first lines of the error and paste them into the IBM Bob chat window.

![](./images/Bob_JavaModernization_Replatform25.png)

![](./images/Bob_JavaModernization_Replatform26.png)

IBM Bob analyzes the issues, identifies that the page is missing and creates it. 

![](./images/Bob_JavaModernization_Replatform27.png)

Then IBM Bob tests that the issue is resolved

![](./images/Bob_JavaModernization_Replatform28.png)

![](./images/Bob_JavaModernization_Replatform29.png)

Finally IBM Bob provides a summary

![](./images/Bob_JavaModernization_Replatform30.png)

![](./images/Bob_JavaModernization_Replatform31.png)

![](./images/Bob_JavaModernization_Replatform32.png)


Now let's test if the new page really works and provides meaningful results.

![](./images/Bob_JavaModernization_Replatform33.png)

Looks good.
Confirm to IBM Bob that everything looks good.

![](./images/Bob_JavaModernization_Replatform34.png)

Then stop the Liberty instance with the commend

    mvn liberty:stop

![](./images/Bob_JavaModernization_Replatform35.png)


# Step 4: Modernize to Java 17 and update the framework from Struts to Angular or React.

## Step 4a: Modernize to Java 17 and update the framework from Struts to Angular.

If you want to modernize to Angular, it is recommended to install nodeJS upfront. 

    curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -
    sudo dnf install nodejs -y

Then enter into the IBM Bob Chat Window:
"**Modernize the application frontend to angular with Java 17 for deployment on Liberty**"
Once IBM Bob has build the code, IBM Bob offers as next steps to deploy the code, enter into the IBM Bob Chat Window something like "**Execute the next steps**"
IBM Bob will then deploy the application, start the application server and do some testing, Then you can do testing on your own. Once everything is fine, you should confirm to IBM Bob that it worked and ask IBM Bob to stop the Liberty server. 
To do so, enter into the IBM Bob Chat Window something like :
"**Everything worked fine, please stop the Liberty server**"

**HINTS:** 
- If you encounter any issue during testing, enter the issue into the Chat window and IBM Bob will try to fix it.
- As IBM Bob uses AI, there might be variations in the flow and what IBM Bob offers as next step.

The modernized application looks like this:
![](./images/simplePharmacy_AngularJS.png)
![](./images/simplePharmacy_AngularJS_2.png)

Test the modernized application. Please check if the logout button works as expected.


## Step 4b: Modernize to Java 17 and update the framework from Struts to React instead of Angular.

If you want to modernize to Angular, you could ask IBM Bob something like **"Modernize the Liberty application frontend to react with Java 17"** 

Once IBM Bob has build the code, IBM Bob offers as next steps to deploy the code, enter into the IBM Bob Chat Window something like "**Execute the next steps**"
IBM Bob will then deploy the application, start the application server and do some testing, Then you can do testing on your own. Once everything is fine, you should confirm to IBM Bob that it worked and ask IBM Bob to stop the Liberty server. 
To do so, enter into the IBM Bob Chat Window something like :
"**Everything worked fine, please stop the Liberty server**"

**HINTS:** 
- If you encounter any issue during testing, enter the issue into the Chat window and IBM Bob will try to fix it.
- As IBM Bob uses AI, there might be variations in the flow and what IBM Bob offers as next step.

Test the modernized application. Please check if the logout button works as expected.

<!--
**Optional**

To refactor the application, you could ask something like:
"Modernize the application frontend to angular with Java 17 with the frontend deployed to quarkus and backend deloyed to Liberty"

-->









# Appendix:

## How to install AMA:

To install AMA, execute the following commands:

On Linux or IOS:

    cd ~
    wget https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/ta/application-modernization-accelerator-local-4.5.2.zip
    unzip bob-lab/application-modernization-accelerator-local-4.5.2.zip
    cd application-modernization-accelerator-local-4.5.2/
    ./launch.sh

On Windows:

    curl https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/ta/application-modernization-accelerator-local-4.5.2.zip --output application-modernization-accelerator-local-4.5.2.zip
    tar -xf application-modernization-accelerator-local-4.5.2.zip
    cd application-modernization-accelerator-local-4.5.2\scripts\windowsPodmanDesktop
    .\launch.bat

Select 1 from the menu which license you are installing this product under

    1) IBM Application Modernization Accelerator 4.5.2 (Evaluation) - L-YWRJ-XY4MQV

Wait until the images have been pulled 

Finally you should see something like

    Application Modernization Accelerator 4.5.2 is available for use at the following URL> http://<hostname>:3000

Try to access the AMA UI via the URL **http://localhost:3000**

**More details:**
- Download AMA from https://www.ibm.com/support/pages/node/7174980
- Install documentation: https://www.ibm.com/docs/en/ama?topic=install

