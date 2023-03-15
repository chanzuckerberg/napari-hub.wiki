## Plugin citations and mentions
There is also a new tab that gives information on citations. To see the prototype, look [here](https://www.figma.com/proto/d3t84J9Uzmj0GZnYROzdQX/Activity-Dashboard?page-id=2175%3A7860&node-id=2196%3A15342&viewport=-458%2C4607%2C0.25&scaling=scale-down&starting-point-node-id=2196%3A15129). We strongly recommend that you cite the plugin (and napari) in any published information that you produce. 

The source of this data is [OpenAlex](https://openalex.org/). Beginning with a _list(?) (Should we say vector? Is list ok here?)_ of DOIs (Digital Object Identifiers) for the canonical or standard, authoritative works in the fields of microbiology, neuroscience, cell science, biology, thermodynamics, and others, we translate the DOIs to OpenAlex ids. Those OpenAlex ids are used to retrieve the publications. We search the publications for papers that cited our plugins. We search the papers that cited our plugins for the 5 papers that cited a plugin most recently and retrieve their data. Then we search the papers that cited our plugins to find the 5 most cited papers. So we are looking at the papers that cited our plugins and then find out how many times _those_ papers are cited. We retrieve the data for the 5 papers that cited us the most. 

1. Translate DOIs to OpenAlex ids.  
2. Which papers in that list of OpenAlex ids cite our plugins? This gives us a list of papers that cited our plugins.  
3. Which 5 of those cited us most recently?  
4. Which 5 of those papers were cited the most times?  

_**Here is a discussion of the various parts of that tab.**_

Please note that different formats for the citation are available, including: APA, BibTex, and RIS. The heading or title section of the tab contains the name of the plugin and a brief overview, as shown below:   
  <img width="831" alt="Citation-information-header" src="https://user-images.githubusercontent.com/113559244/225395047-51931969-076f-4cbc-8486-9d0dc5fa7c9e.png">  

The next section, **How this plugin has been cited**, has three sub-sections: **Top citations**, **Most recent citations**, and **Top fields citing this plugin**. The **Top citations** section looks like this:   
  <img width="831" alt="how-this-plugin-has-been-cited" src="https://user-images.githubusercontent.com/113559244/225398499-fe3414cf-2b6d-4273-95a5-5222570f69f9.PNG">  
This information comes from ...  

**Most recent citations** looks like this:  
  <img width="831" alt="most-recent-citations" src="https://user-images.githubusercontent.com/113559244/225401519-42206d82-2e5a-4702-a61b-c5b986a06c26.png">  
Notice that there is a link to all the citations at the bottom of this section. 
This information comes from ....  

**Top fields citing this plugin** looks like this:   
  <img width="831" alt="top-fields-citing-this-plugin" src="https://user-images.githubusercontent.com/113559244/225403274-62a9e0ef-17ac-447b-8012-999346ebad04.png">  
This information comes from ....  




