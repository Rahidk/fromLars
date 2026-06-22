The simplePharmacy-Bob tutorial is based on the Healthcare application at
https://github.ibm.com/skol/bob-client-bootcamp/tree/main/Healthcare

It shows the end-to-end flow from assessment to modernization to Liberty and finally the modernization of the front-end.

It uses the following tools:
- Application Modernization Accelerator (AMA)
- Application Modernization Accelerator Dvelopment Tools (AMA Dev Tools)
- IBM Bob

You can find the tutorial here:

https://github.ibm.com/Lars-Besselmann/simplePharmacy-Bob-Repository/blob/main/lab-tutorial/Tutorial_README.md

The related videos are here:
- Replatforming to Liberty: https://ibm.box.com/s/20pt7b8dngfuq7rakcc2ylcn5o0nxuub
- Modernization to Java 17 and Angular JS: 
 https://ibm.box.com/s/9g5msk900hlwd8vkzec579gumdbv6jtn


The tutorial does not use the original application but a tweaked one as the original application does not have any replatforming issue and could run without any code change on Liberty with Java 8, see

![](AMA-Assessment_Original_App.png)

Therefore I tweaked the application to include some breaking changes that get visible in our tools. I added two issues:
- I added a logout button which uses APIs that are not available in Liberty and therefore will cause the application to fail on Liberty. 
    - AMA will flag that there is a recipe available to resolve this issue. 
    - AMA Dev Tools will offer to run an automated fix.
- I added some code that will use older APIs not available in Liberty. 
    - AMA will flag this as an issue without a recipe. 
    - AMA Dev Tools will list it under self-directed fix and will mention that there is an assisted help available in watsonx Code Assistant.


# Requirements
To do the labs, some software must be installed. This is listed below.
If you do not want to install everything locally, you could use a TechZone environment.
- The following TechZone environment has git, maven and AMAalready installed:
https://techzone.ibm.com/collection/mo-re--ama-demos-and-environment/environments
- For details how to request and access it, use the following instructions:
https://ibm.ent.box.com/s/y8g546u5edlpk1ofzf72w60p8ey34gwr



## Mandatory software

### IBM Bob IDE (bobide)

**Install the IBM Bob IDE (bobide 1.0.1 or newer)**
Install IBM Bob package from the location that was provided to you as part of the onboarding. 
For example: https://ibm.ent.box.com/s/tvafmwbzrp9sivo39brnhnefcfr5x1g5



**Other mandatory software**

- Software required by the **IBM Bob Java Modernization workflow**
    - SDKMAN! (for Linux/Mac/WSL)
    - WinGet (for Windows)
- To build and test the application
    - Java Development Kits (JDK)
        - Java 8 SDK: For the replatforming to Liberty with Java 8
        - Java 17 or Java 21 SDK: To do the Java upgrade part of the lab
- To build the application
    - Apache Maven Version: 3.6.0 or higher
    - Git

**You will also need the zip files from within this git repository folder source-project**
https://github.ibm.com/Lars-Besselmann/simplePharmacy-Bob-Repository/tree/main/source-projects

# Recommended software
Optional but required if you want to do all parts of the lab:
 
**Application Modernization Accelerator**
Purpose: Tool to review the assessment results including estimation of efforts (otherwise we use the reports)

How to install:
- Docker or Podman must be installed already
- Download AMA from https://www.ibm.com/support/pages/node/7174980
- Install documentation: https://www.ibm.com/docs/en/ama?topic=install

**Application Modernization Accelerator Developer Tools**
Purpose: Tool to modernize Java applications without Bob – useful for comparing capabilities

How to install:
- Download the vsix file via wget command (for Windows, you need to use PowerShell)

    wget https://ibm.gallery.vsassets.io/_apis/public/gallery/publisher/ibm/extension/ama-dev-tools/latest/assetbyname/Microsoft.VisualStudio.Services.VSIXPackage -O ibm.ama-dev-tools.vsix

You can install it into Bobide via the Extensions menu **Install from VSIX**

**Liberty Developer Tools**
Purpose: VS COde Plugin to start and stop Liberty from the IDE and get additional features like code and configuration assistance

How to install:
- Download the vsix file via wget command (for Windows, you need to use PowerShell)

    wget https://Open-Liberty.gallery.vsassets.io/_apis/public/gallery/publisher/Open-Liberty/extension/liberty-dev-vscode-ext/latest/assetbyname/Microsoft.VisualStudio.Services.VSIXPackage -O Open-Liberty.liberty-dev-vscode-ext.vsix

 You can install it into Bobide via the Extensions menu **Install from VSIX**
