For data filtering we provide the Filter interface. Filters can be registered at processing services like the DataSlicer and have to implement the Filter interface. Multiple filters are combined with the logical "and" paradigm. As shown in the figure below, filters take a data array together with options. The filter will delete not matching data from the array and returns it together with a list of time spans where continuous data is present (this could be used to find the data in the complete array again).
![Filter block diagram](https://raw.githubusercontent.com/OpenDiabetes/OpenDiabetesVault-engine/master/doc/filter_block.jpg)

We identified basically two types of filters:
* Time-Related Filter:
![Filter block diagram](https://raw.githubusercontent.com/OpenDiabetes/OpenDiabetesVault-engine/master/doc/filter_block.jpg)

* Threshold-Related Filter:
![Filter block diagram](https://raw.githubusercontent.com/OpenDiabetes/OpenDiabetesVault-engine/master/doc/filter_block.jpg)