# Plugin Developers Start Here

Developers are strongly urged to complete the [CITATION.cff](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files) file for their plugin, even for existing plugins. An [ORCID ID](https://orcid.org/) is not required but it is highly recommended to complete this file: 
1. Go to your plugin directory on GitHub.
2. Click the `Add file` button on the top right of the directory window. 
3. Choose `Create new file` from the dropdown.
4. On the next screen that appears, enter `citation.cff` where it says `Name your file ...`. A blue bar appears across the top of the new file window.  
5. Click the `Insert example` button on the blue bar to get the template for the file. 
6. Enter the correct data in the fields provided.   
7. Scroll down, add a description (optional), and save the file. 

Here is another example of [citation.cff](https://citation-file-format.github.io/#/what-is-a-citation-cff-file). We use `citation.cff` to compile the list of plugins we gather statistics about. We pull a list of only those plugins that have this information completed. That list of plugins is used to gather citation statistics which are displayed on the plugin documentation page in the _Citations_ tab, as explained below.    

# Overview
The `Citation` tab is a tab on the plugin page that provides citation reference data for the plugin. We urge you to cite the plugin (and [napari](https://napari.org/stable/#citing-napari)) in any published information that you produce. The napari citation looks like this:  

napari contributors (2019). napari: a multi-dimensional image viewer for python.  
[doi:10.5281/zenodo.3555620](https://zenodo.org/record/3555620)

**Note:** This DOI will resolve to all versions of napari. To cite a specific version please find the DOI of that version on our [zenodo page](https://zenodo.org/record/3555620).


# Citation Statistics  
Citation statistics are based on what we find in [OpenAlex](https://openalex.org/). This is the simplified process:
* A list of all plugins that have the `citation.cff` file in their metadata on GitHub is retrieved. 
* The [DOIs](https://www.doi.org/) (Digital Object Identifiers) in the `citation.cff` are translated to OpenAlex ids.  
* A list of papers that cited <!-- those OpenAlex ids? --> our plugins is created. For the sake of illustration let's call it _Cited Plugins_. 
* Locate the 5 papers in _Cited Plugins_ that cited the plugin most recently.
* Locate the 5 papers in _Cited Plugins_ that were cited the most times by other publications.  

Once we have this information, we present it on the Citations tab for each plugin. 

<!-- Dannielle, I just don't think we need this: "Beginning with a list of DOIs (Digital Object Identifiers) for the canonical or standard, authoritative works in the fields of microbiology, neuroscience, cell science, biology, thermodynamics, and others, we translate that list to OpenAlex ids. Those OpenAlex ids are used to retrieve the publications. We search the publications for papers that cite the plugins. Now we have a list of papers that cited our plugins.  We search that list for the 5 papers that cited a plugin most recently and retrieve their data. Then we search the papers that cited our plugins to find the 5 most cited papers." -->

# Tour of the Citations Tab
## Heading or title section  
The heading or title section of the tab contains the name of the plugin and a brief overview, as shown below:   
  <img width="831" alt="Citation-information-header" src="https://user-images.githubusercontent.com/113559244/227043180-88e0337f-565e-4726-a571-d3313ecf52fd.png">  

The citation is available in different formats, including APA, BibTex, and RIS. 

## How This Plugin has been Cited  
The next section has three sub-sections: **Top Citations**, **Most Recent Citations**, and **Top Fields Citing this Plugin**. 

### Top Citations  

  <img width="831" alt="how-this-plugin-has-been-cited" src="https://user-images.githubusercontent.com/113559244/227045422-e41085c8-386e-4fce-a918-d12ae7b5b2b4.png">     

It displays up to three papers that have cited the plugin. There is a citation and abstract of the plugin. These papers are the ones that have the most citations from other papers. Notice that the graphic shows three papers that have been cited by other papers 140, 39, and 17 times respectively. The plugin has been formally cited 23 times but these three highlighted papers were cited by other papers 140, 39, and 17 times.  Here is an illustration: 
   
  <img width="831" alt="how-this-plugin-has-been-cited" src="https://user-images.githubusercontent.com/113559244/227055814-c75d2404-7677-49fb-bfc0-53f554524fb0.png">

### Most Recent Citations  
 
  <img width="831" alt="most-recent-citations" src="https://user-images.githubusercontent.com/113559244/225704064-9b83bb02-8b91-42f9-97c6-1876ab093d01.png">   
  
The screenshot shows the papers that have cited the napari plugin most recently at 3 weeks ago, 2 months ago, and 2 months ago.   

Notice that there is a link to access all the citations at the bottom of this section. 

## Top Fields Citing this Plugin
This section looks like this:   
  <img width="831" alt="top-fields-citing-this-plugin" src="https://user-images.githubusercontent.com/113559244/225704744-8488180d-dd21-4f3c-be70-c2e0ed10ac0c.png">  
  
The top fields citing this plugin are determined by ......

## Reminder
Developers are urged to fill in the [citation.cff](https://citation-file-format.github.io/#/what-is-a-citation-cff-file) file on GitHub for their plugins. We pull a list of only those plugins that have this information completed. 