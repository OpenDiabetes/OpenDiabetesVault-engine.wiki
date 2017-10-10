OpenDiabetesVault is all about managing diabetes related data.
Thus, it's no suprise we offer a lot of options to import or export data from different sources.
In this document you find a brief summary of the implemented options.

## Import
### JSON Import
This importer imports a exported database as json format.

### Medtronic Carelink CSV
This importer imports the CSV files from the [Medtronic Carelink Platform](http://carelink.minimed.eu)

### Freestyle Libre CSV/TXT
### Google Fit CSV (from Google Takeout)

## Export
### JSON Export
This exporter exports the database as json format.
It is basically a extended key-value format with a second value and annotations.
The purpose is to ensure a easy transfair of preprocessed data to other instances of ODV or external programms like machine learning frameworks.

### OpenDiabetesVault CSV 
This format wants to combine the accessable data in a clean and compact way.
It is mainly used for visualization purposes.

TODO Add explaination as soon as format is fixed