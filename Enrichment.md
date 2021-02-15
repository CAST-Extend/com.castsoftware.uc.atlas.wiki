The Atlas extensions offers a simple and intuitive way to pilot the Demeter ( Grouping and tags ) extension, simply from a web interface.
You can then launch the different actions of Demeter without having to launch any cypher command.

After the login, you can start exploring the "Enrichment" related to the different actions of Demeter.

## Agents 

![Demeter Agents](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.atlas/master/doc/enrichment/Agents.png)
 
You can choose to automatize the Demeter grouping actions with the assistants. If they are activated, they will wait for their specific tags ( indicated in the boxes below ) to performs the corresponding actions.   
For more information on the grouping operations, please refer to the official [Demeter Documentation](https://github.com/CAST-Extend/com.castsoftware.uc.demeter/wiki).

For example, if you chose to activate the "Level Agent", by default, every nodes where you put the **$l_** tag prefix will be regrouped under a new level.  

To avoid any impact on the performance, the different daemons take an average of 2 seconds to discover the tags, the grouping can take up to a few seconds on very large applications.   
In Imaging, you'll need to refresh the different view to see your grouping appears.

## Tags 

Quickly discover your applications by flagging the different parts of it, to better identified them in CAST Imaging.  
This process helps to instantly leverage some value on the different applications.

⚠️  To start applying tags, please select in the application that you want to tag in the box located on the top-right corner.

![Tags panel](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.atlas/master/doc/enrichment/Tags.png)

You can now select in the tree the different tags that you want to applied (click on the little triangles next to the text to expand each section). The tags highlighted in blue means that this particular tags is a good candidate for your current application.

You may have more details and a description of the tag by clicking on it. ( More documentation is coming )  
Once all your tags selected, click on the "Execute" button at the bottom of the tag card and wait for the completion of the different operations.

You can now go back to Cast Imaging, and in the search panel, see the different tags created by the extension.