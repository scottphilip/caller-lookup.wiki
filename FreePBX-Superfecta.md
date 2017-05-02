# Overview
When you install CallerLookup on a FreePBX distro, a new source in the Admin > CID Superfecta > Scheme will become available named 'CallerLookup'

# Configuration
If you add CallerLookup to a Superfeca scheme you can click the configuration icon which shows the Configuration Form.  The form contains the following fields;

#### Google Account
* Email
* Password
* Dual Factor Login Secret
#### Default Region
The region that will be assumed no international code is supplied in the caller id.
#### Spam Threshold
When the credibility score of the caller is equal to or lower than this threshold, the call will be identified as Spam.  The scale is from 10 meaning highly unlikely to be a nuisance call through to 1 which would mean the number has been identified as a regular source of unsolicited calls.
#### Add to Phonebook
If a name is found for the caller id and is not identified as spam, if Yes is selected the name and number will be saved to the Asterisk Phonebook
#### Add to Blacklist
If the caller id is identified and falls below the Spam Threshold, it can be added to the Asterisk Blacklist.

# Screen Shots

### CallerLookup Source
![CallerLookup Superfecta Source](https://raw.githubusercontent.com/scottphilip/caller-lookup/master/Assets/HelpImages/Superfecta-CallerLookup-Source.png)

### Configuration Form
![Configuration Form](https://raw.githubusercontent.com/scottphilip/caller-lookup/master/Assets/HelpImages/Superfecta-CallerLookup-ConfigForm.png)

### Debug/Test
![Debug/Test Window](https://raw.githubusercontent.com/scottphilip/caller-lookup/master/Assets/HelpImages/Superfecta-CallerLookup-Source-Debug.png)

