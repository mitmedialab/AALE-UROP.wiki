# AALE-UROP Project

* Relevant Resources: [https://github.com/mitmedialab/AALE-UROP/wiki/Resources](https://github.com/mitmedialab/AALE-UROP/wiki/Resources)

Rough initial approach statement: Basically, it will revolve around setting up some code that can take standard data from a form (we'll probably use DocAssemble for this but technically don't need to in order to get the automated web transaction done) and we need to set up a straw man server to act as the governmental "secretary of state" corporations division form-based process (could just be a node server at a different IP address on the same server, in a pinch).  

Start:

* Create containers (Docker?)
    * Database (initialize the database and nothing else)
    * Create PDF Sub-Directory
    * Add in python script to automate initialization
    * Create another container to make sure it's automated
* Web Scraper
    * Python Script (refer to book resource)
    * Make a dummy website replicating Secretary of State
* Logging
    * Explore best options for logging container processes
* Data Structure
    * Parsing through PDFs for key information (interacting w/ Database)
    * Interacting with file directory
    * Bundle PDF and Database Information

