# Install the extension

## Deploy Atlas

Once the nupkg extracted you should see the following files / folders : 
*  licenses/ containing the information on the licence of this project 
*  ReadMe.md this documentation as a ReadMe file
*  **Atlas_2.2.0.exe** the installer of Atlas

Launch **Atlas_2.2.0.exe** and choose in which folder you want to deploy the platform.
Once the extraction done, open that folder 

### ⚠️ If Node.js v14 or above is not installed on the machine
Launch the **node-v14.16.1-x64.msi** and install Node js on your machine.

### Deploy Atlas as a Windows service
To install and configure Atlas, launch **install.bat** in **Administrator mode**. This batch will fetch and deploy the latest libraries used by Atlas.
Once the installation is done, Atlas should run as a service on your instance.

### Deploy the extensions 
💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. 
In you **neo4j.conf** file ( most of the time in %PROGRAM DATA%/Cast/ImagingSystem/neo4j ) 
Edit the line to allow the custom extensions to run  :
Change `dbms.security.procedures.unrestricted=apoc.*`
to `dbms.security.procedures.unrestricted=apoc.*, *`
For more information, please refer to the official documentation.


Go to the extensions/ folder in the Atlas directory. Are now displayed 3 subfolders:
* ArtemisWorkspace containing **artemis-extension-X.X.X.jar**_ with X.X.X the name of the current version_
* DemeterWorkspace containing **demeter-extension-X.X.X.jar** _ with X.X.X the name of the current version_
* Paris containing ** Paris-X.X.X.jar**  _ with X.X.X the name of the current version_

Copy **all ** the .jar files to your neo4j plugin folder ( located under %Imaging system path%/neo4j/plugins )

Restart you Neo4j service to apply the modifications ( The service is named _CAST Imaging - Neo4j Graph Database_ )


### Configure the extensions

Once the extensions installed go back to the Atlas Platform now running on [localhost:3000/atlas/main](localhost:3000/atlas/main)
Log into the Neo4j Database with the default Imaging credentials for Neo4j.

Go to the Administration panel of Atlas ( Cog icon on the side navigation bar ), navigate to the **Artemis parameter tab**
and under the _Configuration of Artemis_ section, replace the **Path to the Artemis workspace** by the path of the **ArtemisWorkspace** on your machine (This workspace is under the extension/ in the deployed Atlas folder). And click on Update the workspace. A message confirming the success of the operation should appear.

**Optional**: Load the frameworks already detected in **Load a new Framework Configuration** by selecting the **framework_X_XXXX.zip** in the updates/ folder of Atlas ( X_XXXX.zip being a timestamp, it varies depending on the releases ). Click on **Load Configuration** , "Done" should be displayed if the operation is a success.


