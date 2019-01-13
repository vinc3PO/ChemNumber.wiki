# How to modify references in ChemDraw schemes
### Step 1 - Draw the scheme
This is the easy part. You draw the scheme the way you want to.  
Then instead of the number you type the reference in bracket \{ref}. The reference name should be the same as the one in the text (see below).  
![capture4](https://user-images.githubusercontent.com/44726655/51084684-7e839d80-172e-11e9-9808-3438622d6f0c.PNG)

### Step 2 - Save the scheme
This not very complicated either. You need to save the scheme as a .CDXML file.  

![capture5](https://user-images.githubusercontent.com/44726655/51084908-2484d700-1732-11e9-937c-105e9542e3c2.PNG)  
 
You **have to** save the scheme in a "scheme" folder where your word document is saved. 

![capture2](https://user-images.githubusercontent.com/44726655/51084968-e4722400-1732-11e9-9c0e-cc53487bbd70.PNG)

### Step 3 - Insert the word document 
The idea is to insert the CDXML document as an linked OLE object. 
Hopefully I have created an easy way to do that. Just click the "insert scheme" button and choose the scheme.  

![capture1](https://user-images.githubusercontent.com/44726655/51085018-9b6e9f80-1733-11e9-9fd0-469036ea5bf8.PNG)

### Step 4 - Update Scheme
This should be the last thing you will do. A backup of your scheme will created of your not numbered scheme in case of emergency.  
Well that is an easy one. First create a CSV list of the reference. Then click the button "update Scheme" and choose the corresponding reference database. 
Because the update of linked document is not automatic in word, you then will have to do 'ctl'+'A' to select everything and then 'F9'.
Et voila!

##  Things to be careful.
* Because the scheme are linked to actual local files and word does not do relative path, the main file and scheme folder are locked in one location. 

