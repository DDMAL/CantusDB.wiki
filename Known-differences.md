
***

This page presents a list of known discrepancies between the old and the new Cantus DB. These discrepancies include: 
* changes/improvements made on purpose;
* functionalities yet to implement where further discussion is needed.

Discrepancies/bugs not listed here should be reported in the github issues. 

***

In the new Cantus DB, so far we spent most of our time on implementing the functionalities, instead of polishing the look of the website. Cosmetic things, such as the font, color, and table styles are likely to be different between the two. No need to report those. If necessary, they will be fixed in the near future. 

### Header
* The drop-down menu at the navigation bar: auto-dropdown not implemented yet. 

### Footer
* Contact form and user login not implemented yet.
* Facebook added.
* Users online not implemented yet. 
* Affiliation pictures not added yet. 

### Homepage - http://206.12.93.196
* “What’s new” section removed. 
* “Sample sources” section removed. 
* The search bar on the top-right corner: it searches both incipit and Cantus ID. Autocomplete and search-as-you-type is not implemented yet.

### News page - https://cantus.uwaterloo.ca/news (header-about-news) removed.

### Indexer list page - http://206.12.93.196/indexers/ (header-about-contributors)
* Indexer search bar: search-as-you-type not implemented yet. 

### Source list page - http://206.12.93.196/sources/
* The content of the Date/origin column is not written as hyperlink, because the century/provenance detail page on the old Cantus DB contains nothing but a title. 
* The century filter has more options on the new Cantus DB. 

### Source detail page - e.g., http://206.12.93.196/sources/123610
* Function menu on the right (below the search bar) not implemented yet. 
* Source info (below the function menu): contributor hyperlink is empty because we don’t have users yet. 
* Hyperlinks for the provenance and century are left blank, because their detail pages contain nothing but a title. 

### Chant search page - http://206.12.93.196/chant-search
* Chant search is designed differently than the old Cantus DB. The keyword search returns the object if the search term is contained in any of its fields. 
* Chant search has two interfaces in the new Cantus (just like in old Cantus): global search and MS search. The two interfaces are different in old Cantus, but they are intentionally made the same on new Cantus (confirmed by Cantus people). 
* There are many options for the keyword search on old Cantus, but in new Cantus we only keep two of them: contains and starts_with. (confirmed by Cantus people)
* Search by melody (the volpiano graphical search interface) is not implemented yet. We want to keep the melody search separate from text search because we don't allow users to search both at the same time. 

### Chant detail page - e.g., http://206.12.93.196/chants/149258
* In melody with text, the volpiano and syllabized text alignment is not implemented yet. 
* List of concordances and the list of melodies is missing entries from external databases.

### Feast list page - http://206.12.93.196/feasts/
* Temporale/Sanctorale division not correct. The number of feasts in both categories don't match the record on the old Cantus DB.
* Cantus people will make an updated list of feast names and codes, to go with the new categorization rules. 

### Feast detail page - e.g., http://206.12.93.196/feasts/2360
* "Most frequent chants" and "Sources containing the feast" not implemented yet. 

### Office list page - http://206.12.93.196/offices/
* One new office added (AD stands for unknown office). 
