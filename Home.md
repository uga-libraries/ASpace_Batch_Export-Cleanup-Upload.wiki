# ArchivesSpace Batching
Hello and welcome to the ArchivesSpace Batching program wiki! This first page will discuss a little about the program and its related project. If you would like to get started installing the software, go here:  <insert link>. For developers, you can see more documentation in the Code Structure wiki page, found here: <insert link>.

## About This Program
This program was developed out of a need from the Hargrett and Russell Libraries at the University of Georgia to streamline and simplify the batch exporting, cleaning, and uploading EAD records. Our initial system was on Archivists' Toolkit (AT). What AT did well was batch exporting EAD records, but they did not come out perfect. We had a perl and XML script that would clean up these records to match what our finding aid website needed for display. That finding aid site is based on XTF and is particular about its needs.

In 2019, the ArchivesSpace Project Manager was hired to migrate the Hargrett and Russell libraries from AT to ArchivesSpace. Since ArchivesSpace does not batch export records easily, this program was designed to match that need. Additionally, the program incorporated cleanup processes to make the EAD records ready for display on our XTF finding aid website.

There are a few things to note:
1. This program is done **on-demand**. It does not automatically export, cleanup, and upload files on your behalf. You have to run the program to do these operations and see the results in almost real time.
2. The cleanup process had a limited data set. If you want the program to clean your EAD records in a way not specified in the program, then [open an issue](https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload/issues) or feel free to fork the repository and submit a pull request. We do encourage anyone who wants more from the program to reach out.
3. The program becomes non-responsive when handling big tasks. We know this is an issue. It's a problem all GUIs suffer from and only the most well-funded and/or clever software development teams can solve it gracefully. We have a bit of wit, but not enough to risk creating and juggling multiple threads. If you have an idea on how to solve this, please feel free to [open an issue](https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload/issues).
