# Abstract

ChemNumbering has been design to help chemistry student during the long process of thesis writing.  
Similarly to ChemNum in LaTex, the ChemNumbering template will allow you to quickly number the molecule in your thesis by replacing the keyword \cmpd{'reference'} by its relative placement in the document.  
ChemNumbering also allow multiple references.

# Installation

## Method 1: Use as a global template
For office 365 with Win10
Copy the template document ChemNumbering.dotm to this folder:  
"C:\Users\#UserName\AppData\Roaming\Microsoft\Word\STARTUP"  
This way the ChemNumbering ribbon will always be there.

## Method 2: Use as a casual template
Copy the template document ChemnNumbering.dotm to any of your folders.   
Double click to open a new document with the ChemNumbering Ribbon.

**Warning:** 
If the template document is moved, removed or renamed all documents created from this template will lose their reference to the template and the ChemNumbering ribbon will be removed.
However, as all information are stored within the document you can restore the ribbon using the method 1 and return to the original reference. 

# Use and misuse
## Use
### Enter Reference
The use of ChemNumbering is pretty straight forward.  
To add a reference type the keyword \cmpd and your reference in bracket. ex: \cmpd{trinitrotoluene}  
To add multiple reference they must be separated by a comma. ex: \cmpd{TNT, DNT, MNT}  
To save you some time you can just click on the 'Insert Reference' button in the ChemNumbering ribbon. 

### Reference to Number
Click the button 'Reference to Number'.
The numbering will start from the beginning of the document. It macro will only search through the main body.  
For each new reference a new number will be created.
For multiple references, the number will be sorted and combined if more than 2 consecutive numbers. ex: 1,3-5  
All the numbers will be bold. 

### Number to Reference
Without a surprise click the button 'Number to Reference'

### CSV list
If you wish to create a csv list of all the references associated with their number, tick the 'Create CSV List' checkbox

## Misuse
ChemNumbering is case sensitive. Therefore \cmpd{EtOAc} will not give the same number as \cmpd{EtOac}.
  
If you want to create a csv list to not saved document an error will be raised. However the reference will be converted to the number.  

You can't create more than 37000 unique references and the size of the reference should not exceed 200 characters. 

Most likely not to work with Mac products or Word online. 

# Tips and Tricks
If you installed the template following the method 1 you can use the shortcut ctr+shift+x to quickly add a reference. 

