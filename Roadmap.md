# JMM Server Web UI Roadmap

The goal is to completely remove the UI in JMM Server and replace it with a WebUI version allowing for use among multiple devices and platforms. To accomplish this, we’ve assigned milestones for the project that highlight advancements in the WebUI. 

## Milestone 0.2
* Login page serving two functions
    * New user signup – user creates a “JMM Account”
    * Normal login for existing users
* Dashboard that display some basic information about your collection
    * Command workers
        * Hasher with current file and remaining file count
        * General with current task and remaining task count
        * Images with current image downloading and remaining image count
    * Recent files	
        * Auto-updating list that sows the recently added files with import status
    * JMM News
        * Pulls the blog post titles from the website, users can click to read article
    * Quick Actions
        * Shows the most used actions, later versions will allow user to customize list
    * Import Folders Overview
        * Shows the import folders, their type and status.
