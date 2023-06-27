# OntoJOG
Streamline building process Java tool (OntoJOG) add terms into the database, creates the OWL module files, vocabulary files as components of the whole ontology and compares the publicly released Ontology against the proposed release. 
* Current [git Ontojog release](https://github.com/schurerlab/OntoJog) is V1.0 (Oct 1, 2021).  
- [ ] Seems the jar is not the same as the repository code
OntoJOG runs in two modes:
## Graphical user interface
![OntoJOG Graphical User Interface](https://github.com/schurerlab/OntoJog/blob/master/documentation/guiOntoJog.JPG)
- [ ] [Generate Ontology]: If the user closes quickly the files might not finish writing.
- [ ] [Run QC]: does not initiate.
- [ ] [Add New Terms]: Pending testing.
## Command line
### Add New Terms
### Generate Ontology
Download Ontojog.jar
Run only generate Ontology
>java -jar Ontojog.jar -nogui -settings=[..\settings.csv] -out=[..\folder] > [fileout.log]
### Run QC
Run generate Ontology and QC report
>java -jar Ontojog.jar -nogui -settings=[..\settings.csv] -out=[..\folder] -generate > [fileout.log]

Replace the text in the square brackets
[..\settings.csv]
[..\folder]
[fileout.log]

For example:
myPath>java -jar Ontojog.jar -nogui -settings=myPath\settings.csv -out=myPath\myNewFolder4owlFiles -generate > fileout.log

myPath is your local directory path, where you would have settings.csv and inside the folder myNewFolder4owlFiles the files will be written, as well as, a log file fileout.log

Notes:
**Add New Terms**
OntoJOG takes a flat CSV or TSV data file and loads it as a table either into a temporary SQLite database or a permanent MySQL database. This table is then used as a reference for creating and generating the OWL files as well as several relationship tables. The relationship tables and the final OWL files are generated based on a CSV mapping file that generates the commands for the OntoJOG to perform and the various options for those commands. The commands from the mapping file are read in two passes to ensure everything is added correctly. In the first pass, all classes and their annotations are inserted into the relationship tables and are assigned IDs as necessary, and in the second pass all axioms and relationships between classes are created. After this process is completed an optional reparenting phase is executed before each module of the ontology is generated into its own OWL vocabulary files with an accompanying module file containing the relationships for the given vocabulary files.
[1](https://link.springer.com/article/10.1186/s13326-017-0161-x)
**Run QC**
Several steps of Quality Control (QC) at different stages in the development process of the ontology were implemented. First, data extracted from external resources is checked for consistency against that original source by the lead data curator. Depending on how the data was extracted (APIs, download of files) this involves different scripts, but in all cases thorough manual expert review. Secondly, while developers load curated data into a local staging database, another QC step is taking place to assure data integrity during the loading process. Thirdly, as soon as the auto-ontology building using OntoJOG finishes, reasoning over the whole ontology checks for consistency of the logical definitions and the ontology itself. In a fourth QC step, the ontologist runs several SPARQL queries against the ontology to retrieve the data and arrange them in a format that can directly be compared to the original datasets; any discrepancies are flagged and resolved between the lead curator, developer and ontologist. Fifth, for each new ontology build, an automated script reads all DTO vocabulary and module files and compares them to the previous version. This script generates reports with all new (not present in the previous version), deleted (not present in current version) and changed classes and properties based on their URIs and labels. These reports are reviewed by curators and ontologists and any expected differences among versions are resolved. Sixth and finally, the ontology is loaded into Protégé and carefully manually reviewed by curators and ontologists. In order to audit the QC process, all the development versions are stored at a private GitHub repository owned by our lab. Only when data is in 100% consistency with original datasets and all QC steps are completed and passed, the ontology is released to the designated public GitHub repository.
[1](https://link.springer.com/article/10.1186/s13326-017-0161-x)
# Data Flow
[input]
[output]