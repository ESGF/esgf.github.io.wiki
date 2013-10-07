
#  ESGF Front End User Guide

Feiyi Wang & John Harney

Contents

  1. [ ESGF Front End User Guide ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    1. [ Overview ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    2. [ Common Navigation Bar ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    3. [ Home Page ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      1. [ Quick Search Box ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      2. [ Institution Info ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      3. [ Resources ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    4. [ Search Page ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      1. [ Results Tab ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      2. [ Autocomplete Text Search ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      3. [ Current Selection ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      4. [ Facet Sidebar Navigation ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      5. [ Facet/Category Browser ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      6. [ Metadata Summary ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      7. [ Geospatial Search ](https://github.com/ESGF/esgf.github.io/wiki/.md)
        1. [ Bounding Box Search Component ](https://github.com/ESGF/esgf.github.io/wiki/.md)
        2. [ Centroid-based search ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      8. [ Temporal Search ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      9. [ Distributed Search ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      10. [ Data Selection and Download ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      11. [ Data Analysis Integration (LAS) ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    5. [ Administration ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      1. [ User Management ](https://github.com/ESGF/esgf.github.io/wiki/.md)
      2. [ Group Management ](https://github.com/ESGF/esgf.github.io/wiki/.md)
    6. [ Login and User Registration ](https://github.com/ESGF/esgf.github.io/wiki/.md)

* * *

##  Overview

As the demand for robust and consistent scientific data distribution platforms
increase, user interface (UI) design and implementation has become one of the
more important tasks in the creation of any scientific data portal. Potential
data consumers, and specifically end users of the ESGF portal, are inevitably
concerned with the manner in which services (e.g. node management, search,
etc) are presented. In general, end users highly value usability. An oft-
studied, yet rarely perfected concept, usability requires careful
consideration in designing interfaces that are easily navigable, flexible, and
intuitive. Moreover, it is imperative to conceive a design amenable to the
evolving architecture and services offered by ESGF. As a result, the ESGF P2P
effort altered the construction of the current gateway to accommodate this
changing infrastructure while maintaining optimal usability.

We present a handful of features as of the current release of the ESGF front-
end (FE), among these features:

  1. Home page, which contains general information on the ESGF project, links to important resources as well as a quick search box. 
  2. Search page, allowing users to conduct a number of operations including search, select, download and analization (through LAS integration when available) 
  3. Administration page, where admins can add/edit group and user account information. 
  4. Login & Registration page, this page allows you to login with openID or register as a new user. 

##  Common Navigation Bar

The following common navigation bar is present on every page - as a short cut
to quickly navigate to a particular function.

  1. Home - home page 
  2. Search - full search page 
  3. Login, this is the login and user registration page. 
  4. Admin, administrator's page (only displayed when admins have logged in). 
  5. Accounts, display of information about the user who is currently logged into the system. 

![NavBar.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

##  Home Page

The home page demonstrates basic overall information for the user and
summarizes the overall feature set of the portal. Many elements of the page
are customizable (institution logo, description, etc). It contains three main
components, the search box, institution information, and resources section.

###  Quick Search Box

This is the quick search box present on the homepage, which allows users to do
free text search. Upon clicking on search button, it will navigate to the full
search page and present the search results.

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=193_2m-nsOzKI0gmgtg6VRbI-
jGxPnBc](http://esgf.org/media/images/wiki/pubimage)

###  Institution Info

Institutions may add descriptions about their activities in this section.

![Description.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

###  Resources

Various resources to external services are linked in this section. Links to
other participating institutions are presented, including an rss subscribe
option to obtain the latest published datasets.

![Resources.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

##  Search Page

The search page provides the user with a variety of search options. It is a
unified, ajax-style interface, where all search services can be viewed and
used in a single page.

![SearchPage.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

  1. free text in the search box 
  2. facets, selected through either facet browsing or facet navigation side bar 
  3. geo-spatial constraints 
  4. temporal constraints 
  5. distributed search 

###  Results Tab

Each result or record is presented with three primary block of information:

  1. Title of the dataset as well as a short description of the dataset. If the supplied description exceed 300 characters, there will be a "more" link at the end. Upon clicking on it, a full description shall be displayed. 
  2. Metadata summary, which displays a summary of information about the dataset (when the dataset result is clicked). 
  3. Action bar, where you can perform various actions to this particular dataset. Pending on the dataset and service availability behind it, the follow operations might be available: 
  4. Add to Cart: select the dataset for further operations, and you can see the current selection through "data cart" tab. Noted that upon selection, the hyperlink is changed to "Remove from cart", which allow you to undo this operation if needed. You can accomplish the same (remove operation) while you navigate to the "data cart". 
  5. Visualize and Analyze: display of the dataset in the LAS analytical software suite (opened in a separate tab). 

![SearchResults.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

###  Autocomplete Text Search

Based on the the facets defined in the system, as you type in the serach box,
the autocomplete feature will show you a list of the matching entries as well
as the number of dataset within.

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1yVxoIotmvXC7tyNmXB1NHBARA9Qv_Dk](http://esgf.org/media
/images/wiki/pubimage)

###  Current Selection

Whenever you make changes to the aforementioned search criterion, the current
selection on the side bar will display a trail of it, that allow you fine tune
the criteria: you can either remove one of them, or all of them. Noted that
the search results page will be refreshed with the latest search results based
on your selection.

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1s9BBBgQ1NLumZzVRdGM4E0pl2cetb8M](http://esgf.org/media
/images/wiki/pubimage)

###  Facet Sidebar Navigation

![FacetSidebar.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

###  Facet/Category Browser

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1Toqtzz7E9Ndx4l65GghC_UzHbva2MqY](http://esgf.org/media
/images/wiki/pubimage)

###  Metadata Summary

Clicking on a search result will give a summary of metadata associated with
the dataset.

![MetadataSummary.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

###  Geospatial Search

####  Bounding Box Search Component

  1. The bounding box search component allows a user to find datasets within a minimum bounding rectangle (MBR). The user is required to enter 2 (or 3) coordinates on the map (see Fig. 2) - either manually or by clicking on the map. 
  2. All inclusive search (encloses) 
  3. Partial inclusive search (overlaps) 

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1zk5YZogfpF1U02mo4TxQBuMqGj8cuOI](http://esgf.org/media
/images/wiki/pubimage)

####  Centroid-based search

  1. The centroid search component allows a user to find datasets within a bounding circle. The user is required to enter 1 coordinate on the map - either manually or by clicking on the map - as well as a radius defined in km (see Fig. 3). 
  2. All inclusive search (encloses) 
  3. Partial inclusive search (overlaps) 

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1exCdDiSmFDuCyT-
YBpLtf1VgPQhyVa4](http://esgf.org/media/images/wiki/pubimage)

###  Temporal Search

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1gZtTym8a6Hp1EVNCdzeudl6PMvzpTPw](http://esgf.org/media
/images/wiki/pubimage)

###  Distributed Search

The ESGF P2P gateway may easily accomodate distributed searches across all
nodes in the federation. The user need only click the "turn on distributed
search" button and the search expands to include datasets from other
institutions. For example, the figure below illustrates a simple local search,
yielding 36 results with a wildcard search.

![Distributed1.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

When the user clicks the ** Turn on Distributed Search ** button, the search
results increase to 248. Note that projects from other institutions (such as
CMIP5 from PCMDI) have been added.

![Distributed2.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

###  Data Selection and Download

The ESGF P2P Gateway allows users to download data through the data cart. The
data cart can viewed in a similar way to the traditional e-commerce "shopping-
cart" application, where users place item selections in a selection bundle in
preparation for checkout.

Users may view their dataset selections in the data cart simply by navigating
over to the data cart tab. The user will see

![DataCartAddition.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

Users may view individual files associated with a dataset by clicking the
"expand" link.

![DataCartAdditionExpand.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

Note that users may download individual files via http by navigating to that
file and clicking the download link. For bulk downloads, we have an option for
creating a wget script. The user need only click the wget link and a bash
script is sent to the end user's local machine.

![WGET.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

Note: In using the script, please refer to the myproxy logon documentation for
certification information.

###  Data Analysis Integration (LAS)

![LAS1.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

![LAS2.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

##  Administration

The ESGF P2P Gateway contains basic administration functionality that allows
pre-determined admins to manage user accounts and specified groups.

###  User Management

![UserManagement.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

![EditUserManagement.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

###  Group Management

![ManageGroups.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

![AddUser2Group.PNG](http://esgf.org/media/images/wiki/fe-user-guide)

##  Login and User Registration

![https://docs.google.com/document/pubimage?id=1j6Ehu79nnh85QI5X9gMt2Kh5cc4NOt
LDs3KNsFhgqBQ&image_id=1AiJbTPj7oUKVrZ2FwNR9ha5pGHhsKk0](http://esgf.org/media
/images/wiki/pubimage)

Oak Ridge National Laboratory Last update: October 17, 2011

