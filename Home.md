UniprotLink is a visual plugin for use in SynBioHub, providing a connection to the UniProt protein database.

# Outline:
UniProtBlastMaster.py - The primary python script responsible for SynBioHub plugin connectivity, API calls, and parsing.

BlastMod.java - File for running the UniProt Java API, related .jar files can be found in lib.

UniProt.html - HTML for UX and UI.

# Backend:

## Protein Determination:
Determination of whether a SynBioHub component is a protein is necessary, since UniProt is specifically a protein database. This is accomplished by parsing the SBOL file for urls associated with specific tags indicative of protein components (e.g.; http://wiki.synbiohub.org/wiki/Terms/igem#partType/Protein_Domain). If SynBioHub's role tags are overhauled in any future update, this parsing methodology may need to be changed.

## Translation:
As UniProt requires an amino acid sequence for querying, the nucleotide sequence supplied by SynBioHub must be translated into a protein sequence. This is accomplished through the use of Biopython's Seq class. 

## BLAST Search:
UniProt's Java API is currently the only API capable of performing BLAST searches. The Java class BlastMod oversees the API query and retrieval. It is compiled and run as a subprocess of UniProtBlastMaster.py. Due to issues with the getEntry function within the Java API, its use results in a massive debugging protocol whenever used. While still technically functional, this results in significant latency. If this issue is repaired in future, this plugin could be restructured to gather all information from the BLAST search. However, due to this issue, only the accessions are retrieved from the BLAST search. These accessions, which are returned in order of correlation, are then written to Results.txt for passage to UniProtBlastMaster.py.

## RESTful API: 
In order to retrieve the rest of the information necessary for the plugin, the Results.txt file is read into UniProtBlastMaster.py. The accession numbers are then individually queried in the UniProt REST API. A JSON formatted object is then returned and parsed for the desired data. This data is fed into a new JSON object, containing all BLAST entries, which is provided to UniProt.html.