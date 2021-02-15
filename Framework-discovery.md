With Atlas, you can piloted the entire _Artemis : automatic framework detector_ extension to fit your different needs in term of framework detection.

### Configuration 
Starts with by configuring the workspace of the extension, if it's not already done. To do so, go to the parameter section ( little cog in the left navigation panel). Once in the parameter section click on "Artemis Parameters".

_View of the Artemis parameter section :_

![Artemis Parameters](https://github.com/CAST-Extend/com.castsoftware.uc.atlas/blob/master/doc/enrichment/ArtemisParameter.png)

Make sure that the "Path to Artemis workspace" is correctly set. The workspace is the installation folder of the Artemis extension containing the different files. 

⚠️ If the path is not properly set, or if you have any Artemis missing configuration files, the extension will not work properly.

#### Pythia

Pythia is a Framework repository, where the popular frameworks discovered during the detection are upload and saved (for future usage).  
If you're interested in this functionality, let me know to get your API Key allowing the access ( CAST Internal only ).

### Detection 

After this step, go the Framework section on the left panel. To start discovery automatically the different frameworks inside your applications.

You should see on the first tab a card similar to this one.

![Framework discovery panel](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.atlas/master/doc/enrichment/ArtemisDetection.png)

Start by selecting in the top-right dropdown box the application concerned by the launch the framework discovery.

You can choose to activate or not the different options of the discovery: 
- Online search : The framewok detection will parse Google, to discover frameworks. The frameworks detected are added to the configuration for future usage.
- Repository search : Parse most populars repositories as Github, Maven, etc..
- Interaction detection : Discover your own internals frameworks by detecting the pieces of code used by multiple applications. (Coming soon)

To detect if a piece of code is a frameworks or not the detector will follow these different steps: 
- Check if the framework is present or not in the internal set of Framework already discovered ( Local Database )
- Retrieve the Framework on Pythia if configured and present on it ( Distant database ) 
- Check on Google ( If the option is activated ) 
- Check the repositories 
- Search internal interactions 

Then when the different options are set.
Choose the language of the detection ( Please refer to the Language Detection Support on the first page of the wiki for more details)

You can now launch the detection.  
⚠️ The detection can take between few minutes, and up to few hours on very large application and if the online detection is activated.

Example of detection on a Cobol application:
![Detection results](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.atlas/master/doc/enrichment/ArtemisResults.png)

The frameworks discovered will be flagged and automatically extracted to their category, if the Demeter extension is present.

You can now start reviewing the different frameworks on the next section.
Please refer to the "Review framework discovery" section.



