## LAB ASSIGNMENT 4

Team 9-2

Venkatesh Ponduri

Class id: 29

Sushmanth Makkena

Class id: 18

***

### LOGIN AND REGISTRATION PAGE

Created an ionic application with login and registration page. In this the user need to register to use the application. The user give email and password as inputs and register the application. Now by giving the same email and password the user gets login into application.


 ![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/001.png)

### HOME PAGE (MASHUP)

After completion of login the user is directed to home page where mashup is deployed. We have used the clarify API as one of the web services where the user can take picture of the thing and upload it to server. After finishing the uploading on clicking the predict button we get the details of the thing which was uploaded as shown below.

 ![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/002.png)

After taking photo and uploading it we get notification as image is uploaded as shown below.
 
![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/003.jpg)




The uploaded image is shown on the top left corner of the page

 

![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/004.jpg)


On clicking predict button we got the results as shown below.

 
![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/005.jpg)


The second web service used is sentiment analysis where we get the positive and negative persentages of the given text. The following image shows the sentiment analysis of text UMKC.

 
![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/006.jpg)





### TEST CASES

1.	Login test case: If user gives correct email and password the user gets login into application, otherwise the user gets a message as wrong email or password.

2.	Registration: After providing proper email address the user can register app and can use old password or new password for registration.

3.	Predict the image: Without uploading the image the user cannot get the details of the image. If he do so he gets information like upload the image first. 


### PLUGIN USED

We have used a plugin in this assignment which is going to be used in project. The plugin used in assignment is camera.

 ![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/007.png)

### PERFORMANCE

To check the performance of the application we have add extinction of y slow in chrome. Now run the application in chrome and click on the extinction. Then we get performance results for each page as shown below.
Login page performance grade is c. 

![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/008.png) 

Login page statistics graphs are shown below

![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/009.png)

Home page performance is grade c.
 
![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/010.png)

Home page statistics.
 
![](https://github.com/CS55551-TEAMAVID-labassignments/LAB-4/blob/master/DOCUMENTATION/011.png)

The application is deployed in android and the results are present in the above screenshots. 

### CONTRIBUTIONS

Venkatesh Ponduri (29): 50%

Sushmanth Makkena (18): 50%

### REFERENSES

http://yslow.org/

https://market.ionicframework.com/plugins

https://www.ibm.com/watson/services/natural-language-understanding/?S_PKG=&cm_mmc=Search_Google-_-Watson+Core_Watson+Core+-+Platform-_-WW_NA-_-sentiment+analysis+api_Exact_&cm_mmca1=000000OF&cm_mmca2=10000409&cm_mmca7=9023222&cm_mmca8=aud-382859943522:kwd-316511594040&cm_mmca9=c4c68f48-af08-4251-9d7f-2a4877dff731&cm_mmca10=209486827870&cm_mmca11=e&mkwid=c4c68f48-af08-4251-9d7f-2a4877dff731|444|126285&cvosrc=ppc.google.sentiment%20analysis%20api&cvo_campaign=000000OF&cvo_crid=209486827870&Matchtype=e




