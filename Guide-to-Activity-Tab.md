## Overview
The activity tab shows installation and maintenance statistics for a particular plugin, including: 
* How many times the plugin has been installed since it was released
* How many times the plugin has been installed in the past 30 days  
* Installs of the plugin in the past year are graphed
* How many commits since released, since created, time of last commit, and number of monthly commits in the past year    

## Topics include: 
* [Installs](#installs)
    * [Data graphs of installs](#data-graphs-of-installs)
    * [Terminology used to describe installs](#terminology-used-to-describe-installs) 
* [Maintenance](#maintenance)
* [Plugin citations and mentions](#plugin-citations-and-mentions)
   
## Installs
We aim to represent plugin installations from plugin users, excluding those done by plugin developers or for non-user purposes, but there are many caveats. For example, since the installation data we utilize is anonymous, we may show multiple installs from a single user. 

We use the [Linehaul project](https://github.com/pypa/linehaul-cloud-function/) to gather install data, which is the same tool used by [PyPI](https://pypi.org/). Linehaul shows all installs, including developer installs used for troubleshooting or building the package. The developer installs can fall into multiple buckets including continuous integration (CI), [mirror installs](https://pypi.org/project/bandersnatch/), and [release candidate installs](https://en.wikipedia.org/wiki/Software_release_life_cycle#Release_candidate). PyPI shows all installs. You can view install data from PyPI at [pypistats.org](https://pypistats.org/). 

We select for installs made by plugin users and exclude as many developer installs as possible. We clean the install data from Linehaul by excluding CI installs such as those from AWS (Amazon Web Services), mirror installs, and release candidate installs. Our data may not match pypi stats due to this data exclusion. (e.g. napari-allencell-segmenter on [the hub](https://www.napari-hub.org/plugins/napari-allencell-segmenter) vs napari-allencell-segmenter [on pypi](https://pypistats.org/packages/napari-allencell-segmenter)).

### Data graphs of installs 
* We show the past 12 completed months from the previous month to the current month. So if it’s January 2023, we show February 2022 through January 2023 as in this example:  

  <img width="738" alt="9208-installs-napari-skimage-regionprops" src="https://user-images.githubusercontent.com/113559244/216457737-0c7fc9b0-8ddc-4e87-8fa0-8aa0a46ff49b.png">

* The dashed line indicating “Public release” aligns with the month it was publicly released, as shown in this example:

  <img width="737" alt="78-installs-vollseg-napari-mtrack" src="https://user-images.githubusercontent.com/113559244/216456692-580c09e3-b35e-44fc-8dc0-874054cf634e.png">

* The data for the first month of the plugin’s public existence may not be for a complete month if the plugin was released at any date after the first of the month. We still show what data we had for that month in aggregate once that month is complete and we are in the next month. In this example, the plugin was released more than one month ago but not two months ago. It shows 1 install in the past 30 days, which may not be all the installs for the current month.   
  
  <img width="744" alt="2-installs-wsi-reader" src="https://user-images.githubusercontent.com/113559244/216461342-79886797-39a0-455a-9f14-38641524be5e.png">

* Graphs are not displayed if a plugin was released in the current month.  
    
  <img width="744" alt="5-installs" src="https://user-images.githubusercontent.com/113559244/216455322-d601731b-ec6d-437b-b387-97bcc2053901.png">

### Terminology used to describe installs 
* If a plugin was publicly released < 7 days ago, we say “**less than a week ago**”.
* If a plugin was publicly released >= 7 days, but < 14 days prior, we say "**a week ago**".
* If a plugin was publicly released >= 14 days, but < 30 days prior, we say "**n weeks ago**". e.g., “3 weeks ago”
* If a plugin was publicly released >=  30 days, but < 24 months prior, we say "**n months ago**". e.g., “7 months ago” or “19 months ago”
* If a plugin was publicly released > 24 months prior, we say "**n years ago**". 
e.g., "2 years ago" or “6 years ago”

## Maintenance
 
If a plugin is on GitHub, the following maintenance statistics are shown:
* Commits since released  
* Commits since plugin repo was created  
* Time of the latest commit  
* Monthly commits in past year are graphed  

Here is an example:
  
 <img width="831" alt="Maintenance-napari-compressed-labels-io" src="https://user-images.githubusercontent.com/113559244/216464680-0ecce634-37e9-4aaa-b787-4b3b31cec025.png">  

The statistics for plugins on GitHub are gathered using the [GitHub API](https://api.github.com/). For more information on GitHub statistics, refer to [Repository statistics](https://docs.github.com/en/rest/metrics/statistics?apiVersion=2022-11-28). Note that the graph refers to statistics from the date the repository was created. The statistics may be inaccurate if a repository is renamed or if it is transferred from one user account to another. 

We do not track statistics for plugins on other platforms. 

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





