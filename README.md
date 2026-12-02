Install with:

remotes::install_github("LobsterScience/lob.archive")


Dependencies should automatically install.


Use lobster.archive() to call the main shiny GUI which allows the user to select unarchived documents from the mapped source file directory, and add information / tags to create the Oracle archive record. The app also allows you to search for existing archive records using the same information / tags, and allows you to export selected files or delete their associated archive records.


#Oracle access is mapped to your credentials by adding the following to your .Rprofile:

oracle.password = "yourpassword"      
oracle.username = "yourusername"      
oracle.server = "yourserver"    

Or however you like to add permanent variables to your global R environment.



The source file directory can also be mapped automatically by adding lob.archive.dir = "chosen file directory" to your .Rprofile (or however you like to add permanent variables to your global R environment).
