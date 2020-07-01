Welcome to the Mobile_Programming_Term_Project wiki!

## Title
CloseT: 당신의 옷장에 가까이

## Team members information (+e-mail address)
- 201533655 유정재 <yy5538012@naver.com>
- 201533665 임홍재 <iihhjj2002@naver.com>
- 201635807 김준호 <inpie212@gmail.com>
- 201635842 이철순 <chirsoon@naver.com>

## Brief description
Do you exactly remember what clothes are in your closet?   
Don't you spend too much time deciding what to wear in every morning?

With 'CloseT', you can check what clothes you have, find the best dress code by matching clothes one by one

## Contents (in details)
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

## Key features (advantages)
### Clothes
1) Displaying registered clothes as a list by categories based on information about clothes.

2) There are two functions for adding clothes photos : taking with the camera or uploading from album

   (Taking with the camera) : since the data is saved as a file, it is imported as the original image, not as a thumbnail image

### Cody
1) Finding the best dress code by matching clothes on a user model.

2) Selected cody can be saved in cody list.

3) User’s face can be changed.

### *Difference with an existing application*
Ability to remove background from pictures and extract only clothing images. (*Grabcut algorithm*)


You can match your clothes directly to customized modeling image.(*with your face*) 




## Required technologies for implementation
### Database - *Firebase*
Firebase is a real-time database on the network provided by Google Cloud Platform.

### Image processing - *Grab cut*
Grab cut is an auto photo cutting software. 

It doesn’t need selection, marking persons, and any input required.
### Others 
Import photos from camera(original data) and album, and leftover functions

## 'CloseT' Demo Image
<img width="1651" alt="1" src="https://user-images.githubusercontent.com/57608392/86169270-52dbb980-bb54-11ea-8944-4521db829f00.png">
<img width="1651" alt="2" src="https://user-images.githubusercontent.com/57608392/86169196-363f8180-bb54-11ea-94aa-477b1d81aa1c.png">
<img width="1651" alt="3" src="https://user-images.githubusercontent.com/57608392/86169668-f200b100-bb54-11ea-8590-3526bded8782.png">
<img width="1651" alt="4" src="https://user-images.githubusercontent.com/57608392/86169687-f7f69200-bb54-11ea-8685-a42f0cae1795.png">
<img width="1651" alt="5" src="https://user-images.githubusercontent.com/57608392/86169692-f9c05580-bb54-11ea-83ab-ce0ece602c6c.png">
<img width="1651" alt="6" src="https://user-images.githubusercontent.com/57608392/86169695-faf18280-bb54-11ea-825f-d15769a8c97c.png">


## 'CloseT' Demo Video
[![Demo Video](https://img.youtube.com/vi/ULXj8qkyqBM/0.jpg)](http://www.youtube.com/watch?v=ULXj8qkyqBM)

## Member did
### Joint Part
Coding of xml and java file.
### 유정재
- Firebase construction and management(Implementing all parts that need database)
- Making final ppt

### 임홍재
- Implementing image processing(grab cut) and gridview enumeration
- Making final ppt

### 김준호
- Designing all parts
- Making initial and final wiki pages
- Making proposal ppt

### 이철순
- Implementing picture uploading and model functions
- Connecting all activities
- Making progress ppt
