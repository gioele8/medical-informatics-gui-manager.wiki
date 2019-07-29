This page provides you a high level overview of the whole project. Pages of the GUI are here presented and discussed. 

# First page 
## screenshot
![first_page](https://github.com/gioele8/medical-informatics-gui-manager/blob/master/screenshots/first_page.png)
## browse Osp...
This section allows to select xml files related to hospital services coded with the DRG coding system. Thousands of services are stored in these files. A summary can be created by clicking 'crea report spese ospedali' after having loaded the hospital report. 

### input
One of these 3 xml files can be chosen as the relative input
```
File da ospedali
   |-report_osp3.xml
   |-Report_osp2_asl.xml
   |-Report_ospedale_ASL_1.xml
```

### output 
The output will be stored into the project directory with the name ***reportSpeseOsp.xml***

## browse Asl...
This section allows to select xml files related to ASL (Local Sanitary Company) prescriptions. A summary of the expenses can be created by clicking 'crea report spese ASL' after having loaded the ASL report. 

### input
```
File ASL sottoscritta
   |-ASL1_Regione1.txt
```

### output 
The output will be stored into the project directory with the name ***reportSpeseAsl1.xml***