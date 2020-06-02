Welcome to the Mobile_Programming_Term_Project wiki!

# Progressed

## -Title
CloseT: 당신의 옷장에 가까이

## -Team members information (+e-mail address)
201533655 유정재 yy5538012@naver.com

201533665 임홍재 iihhjj2002@naver.com

201635807 김준호 inpie212@gmail.com

201635842 이철순 chirsoon@naver.com

## -Brief description
Do you exactly remember what clothes are in your closet?

Don't you spend too much time deciding what to wear in every morning?

With 'CloseT', you can check what clothes you have, find the best dress code by matching clothes one by one

## -Contents (in details)
### Cloth management           
1. Clothes Registration
      1) Taking a picture of your clothes and registering them.
      2) Entering information about clothes when registering them. (ex. type, color, brand, price, proper situation..)

2. Clothes List
      1) Displaying registered clothes as a list by categories based on information about clothes.

3. Clothes Removal
      1) If clothes are thrown away or lost removing clothes from a closet.

**Simultaneously with**
**Real time database (firebase)**

### Cody
1. Clothes matching
      1) Displaying registered clothes as a list by categories based on information about clothes.
      2) Matching clothes on a user model. (with the user’s face)
         
2. Coordination list
      1) After creating the coordination, you can save it to the coordination list and view it anytime.

3. Support shopping
      1) If you screenshot and store the clothes you want to buy before buying clothes, you can check if they match well with your existing clothes by matching them with the clothes you already have.


 
                                   

      

## -Key features (advantages)
### Clothes
1) Displaying registered clothes as a list by categories based on information about clothes.

2) There are two functions for adding clothes photos : taking with the camera or uploading from album

   (Taking with the camera) : since the data is saved as a file, it is imported as the original image, not as a thumbnail image

### Cody
1) Finding the best dress code by matching    
    clothes on a user model.

2) Selected cody can be saved in cody list.

3) User’s face can be changed.

### Difference with an existing application
Ability to remove background from pictures and extract only clothing images. (Grabcut algorithm)

You can match your clothes directly to customized modeling image.(with your face) 




## -Required technologies for implementation
### Database - Firebase
Firebase is a real-time database on the network provided by Google Cloud Platform.

### Image processing - Grab cut
Grab cut is an auto photo cutting software. 

It doesn’t need selection, marking persons, and any input required.
### Others 
Import photos from camera(original data) and album, and leftover functions

### Android GUI
Android GUI is the graphical and usually touch-sensitive display on a mobile device, such as smartphone or tablet, that allows the user to interact with the device’s apps, features, content and functions.

## -Implementation 
### Basic Screen
![Basic Screen](https://github.com/KimJunho97/Mobile_Programming_Term_Project/blob/master/Presentation/%EA%B7%B8%EB%A6%BC1.png?raw=true)
  
### Cloth Management 
![Cloth Management](https://github.com/KimJunho97/Mobile_Programming_Term_Project/blob/master/Presentation/%EA%B7%B8%EB%A6%BC2.png?raw=true)
    
### Cody
![Cody](https://github.com/KimJunho97/Mobile_Programming_Term_Project/blob/master/Presentation/%EA%B7%B8%EB%A6%BC3.png?raw=true)

## -Member did
### Joint Part
Coding of xml and java file.
 
### 유정재
Firebase construction and integration (all parts of database)

### 임홍재
Implementation of image processing. (grab cut)

### 김준호
-All design parts

-Mange wiki page
       
-Proposal ppt 

### 이철순
-Picture upload 
       
-Avatar function

-Connect each activities

-Progress ppt





## -Your timeline! 

4.13~4.17 : creating team, selecting subject
       
4.20~5.01 : creating wiki page, making and presenting proposal presentation
       
5.04~5.08 : Making XML files, studying image processing tool
       
5.11~5.15 : Continuing Making XML files, making login java file, studying image processing tool
       
5.17~5.29 : Constructing firebase(DBMS), connecting firebase with java files, making closet, cody java files, implementing image processing tool
       
6.01~6.12 : Implementing image processing tool, connecting firebase with java files, designing XML files, making progress presentation
       
6.15~6.26 : Designing XML files, debugging & Testing
       
6.29~7.03 : Preparing final presentation, finishing wiki page
       
7.06~7.10 : final presentation
       