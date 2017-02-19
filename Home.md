# What is _**SpectroElectro 2000**_?

_**SpectroElectro 2000**_ is my homemade Java project for plotting and analysis of absorption spectra (UV-_vis_-NIR) and cyclic voltammograms. These charts are playing key part for determining properties of materials, which are used in organic electronic. More information about design and analysis of semiconducting materials for organic electronic you can find in this publication [here](http://pubs.rsc.org/en/content/articlelanding/2013/cs/c3cs60257e#!divAbstract).

### Import & export of data
Program reads the raw data files and plot it on the screen. The main chart can show multiple scans, which helps to find the most fitting data set, which can be used e.g. for publications. Raw files are either in _.ocw_ (_Oracle Configuration Watch_) or _.csv_ (_Comma Separated Values_) files. Finally the data can be exported from the program to MS Excel or _.csv_ file to be used in commonly used program for data visualization.

### Data analysis
Apart from data visualization this program can determine values of ionization potential (IP) and 
electron affinity (EA), which could be, with a certain degree of approximation, termed HOMO and LUMO, respectively (from cyclic voltammograms). Furthermore it helps to calibrate cyclic voltammograms by using IP from ferrocen measurement. Finally it determine the optical band gap from absorption spectra

## Screenshots
![](https://github.com/wkrzywiec/SpectroElectro_2000/blob/master/spectroelectro1.PNG) ![](https://github.com/wkrzywiec/SpectroElectro_2000/blob/master/spectroelectro2.PNG) ![](https://github.com/wkrzywiec/SpectroElectro_2000/blob/master/spectroelectro3.PNG)

## Further to do

Despite the lot of work which has been already done there are still some features which have not been added or configure properly. Here is the list of things which still needs to be done:
* Optimise the GUI
* Enable export data to _.csv_ and Excel file of multiple scans
* Add analitical features