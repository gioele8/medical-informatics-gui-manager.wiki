This page provides you a high level overview of the whole project. Pages of the GUI are here presented and discussed. 

# Home page 
## screenshot 
![home page + login](https://github.com/gioele8/medical-informatics-gui-manager/blob/master/screenshots/homepage_with_login.png)

## Intro
This is the main page of the application. It allows to access the manager by entering your credentials. These are present into file ***utenti.txt*** and by providing the correct ID and correct password you'll be forwarded to the correct section. A nice voice-over claiming your name will drive you to it.  
Depending on the user's category you belong to you gain access to:
1) Administrator page 
2) Standard user page 

# Administrator page
## screenshot
![first_page](https://github.com/gioele8/medical-informatics-gui-manager/blob/master/screenshots/admin_page.png)

## intro 
This section allows you to 
1) Register a new user (can be admin or standard) 
2) See the timestamps when user accessed to the platform
3) Consult a calendar
4) Send broadcast communications

## calendar
### screenshot 


## broadcast message page
###screenshot 
![first_page](https://github.com/gioele8/medical-informatics-gui-manager/blob/master/screenshots/broadcast.png)

# Standard user page
## Intro 
Page devoted to statistics and reporting of hospital and ASLs (Local Health Company).
Every button brings to a different page. Several statistics regarding patients and glucose pharmacokinetics modeling are done and showed in different plots. 
Once again, a calendar and the broadcast chat can be accessed from this section. 

### screenshot 
![first_page](https://github.com/gioele8/medical-informatics-gui-manager/blob/master/screenshots/standard_user_page.png)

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