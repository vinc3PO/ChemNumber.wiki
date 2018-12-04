# Use and misuse
## Use
### Insert a reference
The use of ChemNumbering is pretty straight forward.  

To add a reference, you start by typing the keyword \cmpd followed by your reference in brackets {}  
ex: _\cmpd{trinitrotoluene}_  

To add multiple reference, they must be separated by a comma.  
ex: _\cmpd{TNT, DNT, MNT}_  

To save you some time you can just click on the 'Insert Reference' button in the ChemNumbering ribbon. 

### Numbering
Click the button 'Reference to Number'.  

The numbering will start from the beginning of the document. It macro will only search through the main body.  
For each new reference, the previous number will be incremented by 1. 
 
For multiple references, the number will be sorted and combined if more than 2 consecutive numbers. ex: 1,3-5  
All the numbers will be bold. 

### Return to the reference
Without a surprise click the button 'Number to Reference'.

### CSV list
If you wish to create a csv list of all references associated with their numbers, tick the 'Create CSV List' checkbox.

## Misuse
ChemNumbering is case sensitive. Therefore _\cmpd{EtOAc}_ will not give the same number as _\cmpd{EtOac}_.
  
If you want to create a CSV list to an unsaved  word document, an error will be raised. However, all reference will be converted to their respective number.  

You can't create more than 37000 unique references and the size of the reference should not exceed 200 characters. 

Most likely not to work with Mac products or Word online. 

# Tips and Tricks
If you installed the template following the method 1 you can use the shortcut ctr+shift+x to quickly add a reference. 

