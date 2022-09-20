# Cantus DB Editor 
Some functionalities and content are available only to logged-in users (indexers). This page lists the interface changes and new content in OldCantus available upon logging-in. 

## Footer
The footer is shared across all pages of the website. 
Before logging in, the rightmost column of the footer displays the login interface. After logging in, in login interface is replaced by the "Admin Navigation" menu, which links to many editing-related pages. 

### My sources - https://cantus.uwaterloo.ca/my-sources
This page lists all sources of the logged-in indexer. It allows the indexer to 
* access the source detail pages (both published and unpublished)
* add new source - https://cantus.uwaterloo.ca/node/add/source (source input form)
* access "Full-text & Volpiano editor" - https://cantus.uwaterloo.ca/edit-volpiano/699578
* access "Proofreading form" - https://cantus.uwaterloo.ca/proofread2/699578 (proofreader privilege required)

### Add Source - https://cantus.uwaterloo.ca/node/add/source (source input form)

### List of indexers - https://cantus.uwaterloo.ca/indexers
After logging-in, extra indexers (those who only have unpublished sources) are included in the list.

### Import feasts from Cantus Index - https://cantus.uwaterloo.ca/feasts-import
Empty page, perhaps due to insufficient privilege.

### Update feasts from Cantus Index - https://cantus.uwaterloo.ca/feasts-update
Empty page, perhaps due to insufficient privilege.

### Publish unpublished chants - https://cantus.uwaterloo.ca/publish-chants
Empty page, perhaps due to insufficient privilege.

### Generate CSV - all published sources - https://cantus.uwaterloo.ca/one-csv
Display a download link for a CSV file containing all chants in all published sources, including the following fields: siglum, marginalia, folio, sequence, incipit, feast, office, genre, position, cantus_id, mode, finalis, differentia, differentia_new, fulltext_standardized, fulltext_ms,volpiano, image_link, melody_id, cao_concordances, addendum, extra, node_id. 

### Source index - https://cantus.uwaterloo.ca/index
Empty page, perhaps due to insufficient privilege.

### Update differentiae - https://cantus.uwaterloo.ca/diff_update
Empty page, perhaps due to insufficient privilege.

### User profile - https://cantus.uwaterloo.ca/user/251435
User-detail page, just like indexer-detail page. 

## Homepage - https://cantus.uwaterloo.ca
In the second column, "What's new" and "Sample sources" are replaced by "My sources" and "Source created by user". 

### My sources
List all sources the user has access to. For each source, allow the user to
* add new chant - https://cantus.uwaterloo.ca/node/add/chant/699578 (chant input form)
* edit chants (Full-text & Volpiano editor) - https://cantus.uwaterloo.ca/edit-volpiano/699578

### Source created by user
A list of sources created by the current user and a link to add new source. 

## Indexer list page - https://cantus.uwaterloo.ca/indexers
After logging-in, extra indexers (those who only have unpublished sources) are included in the list.

## Items count page - https://cantus.uwaterloo.ca/content-statistics
Available under Navbar - About, after logging in. Gives the numbers of published/unpublished chants/sequences. 

## Source list page - https://cantus.uwaterloo.ca/sources
After logging in, unpublished sources are available in the list. 

## Other pages
Generally, whenever a page displays a list of chants/sources, unpublished items should be visible only to logged-in users. 