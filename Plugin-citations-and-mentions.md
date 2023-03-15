## Overview
There is also a new tab that gives information on citations of plugins. To see the prototype, look [here](https://www.figma.com/proto/d3t84J9Uzmj0GZnYROzdQX/Activity-Dashboard?page-id=2175%3A7860&node-id=2196%3A15342&viewport=-458%2C4607%2C0.25&scaling=scale-down&starting-point-node-id=2196%3A15129). We urge you to cite the plugin (and napari) in any published information that you produce. Developers are urged to fill in the [citation.cff](https://citation-file-format.github.io/#/what-is-a-citation-cff-file) file on GitHub for their plugins.  We pull a list of only those plugins that have this information completed. 

## Source of citation data
The source of this data is [OpenAlex](https://openalex.org/). Beginning with a list of DOIs (Digital Object Identifiers) for the canonical or standard, authoritative works in the fields of microbiology, neuroscience, cell science, biology, thermodynamics, and others, we translate the DOIs to OpenAlex ids. Those OpenAlex ids are used to retrieve the publications. We search the publications for papers that cited our plugins. We search the papers that cited our plugins for the 5 papers that cited a plugin most recently and retrieve their data. Then we search the papers that cited our plugins to find the 5 most cited papers. These most cited papers could have been cited by any other publication. 

This is the simplified process:
1. Translate the DOIs of the canonical publications to OpenAlex ids.  
2. Which papers in that list of OpenAlex ids cite our plugins? We now have a list of papers that cited our plugins.  
3. Which 5 of _those_ cited us most recently?  
4. Which 5 of those papers were cited the most times by other publications?  

## Various parts of the citations tab
### Heading or title section  
The heading or title section of the tab contains the name of the plugin and a brief overview, as shown below:   
  <img width="831" alt="Citation-information-header" src="https://user-images.githubusercontent.com/113559244/225395047-51931969-076f-4cbc-8486-9d0dc5fa7c9e.png">   
The citation is presented below the graphic in different formats, including APA, BibTex, and RIS. 

### How this plugin has been cited  
The next section has three sub-sections: **Top citations**, **Most recent citations**, and **Top fields citing this plugin**. 

#### Top citations
The **Top citations** section looks like this:   
  <img width="831" alt="how-this-plugin-has-been-cited" src="https://user-images.githubusercontent.com/113559244/225398499-fe3414cf-2b6d-4273-95a5-5222570f69f9.PNG">  
It displays a citation and abstract of the papers that have cited our plugins the most.  Notice that the graphic shows 3 papers that cited napari plugins 140, 39, and 17 times.  _(Where are the other 2 of the top 5 most cited papers?)_

#### Most recent citations
This section looks like this:  
  <img width="831" alt="most-recent-citations" src="https://user-images.githubusercontent.com/113559244/225401519-42206d82-2e5a-4702-a61b-c5b986a06c26.png">  
Notice that there is a link to all the citations at the bottom of this section. 
The screen shot shows the papers that have cited napari plugins most recently, 3 weeks ago, 2 months ago, and 2 months ago.   

**Top fields citing this plugin** looks like this:   
  <img width="831" alt="top-fields-citing-this-plugin" src="https://user-images.githubusercontent.com/113559244/225403274-62a9e0ef-17ac-447b-8012-999346ebad04.png">  
This information comes from ....  




