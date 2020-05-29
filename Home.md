# ArchivesSpace Batching
Hello and welcome to the ArchivesSpace Batching program wiki! This first page will discuss a little about the program and its related project. If you would like to get started installing the software, go here:  <insert link>. For developers, you can see more documentation in the Code Structure wiki page, found here: https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload/wiki/Code-Structure.

## Summary

This application batch exports records from ArchivesSpace in EAD, MARCXML, Container Label, or PDF form. Additionally, it can run exported EAD records through a series of cleanup processes. Lastly, a user can download the XTF version to upload .xml or .pdf files to their instance of XTF.

## Requirements

1. Python 3 installed on your computer. You can install python using the following link: https://www.python.org/downloads/
2. Your ArchivesSpace Instance's API URL (8089), XTF hostname URL, XTF remote path for EAD files, and XTF indexer path to re-index new and/or changed files.