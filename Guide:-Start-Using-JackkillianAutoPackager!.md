# Guide: Start Using JackkillianAutoPackager!
***  
It is assumed that you already have **JackkillianAutoPackager** installed. If not [click here to go to the installation guide](https://github.com/Jackkillian/Jackkillian-Auto-Packager/wiki/Guide:-Installing-JackkillianAutoPackager)  
And then run the file.
***
A window will pop up looking like so:  
***  
![Screenshot of JackkillianAutoPackager](https://i.imgur.com/mvvfTjyg.png)  
_Screenshot of JackkillianAutoPackager on Mac OS X - Step 1_  
***  
As you can see, there are two entries. The top is files to move, and the bottom is project path. Please make sure to set your project path. It is needed for other functions. The file copier is in alpha mode, so please be careful when you use it. It may harm your files.
***
## Creating your main code
When you click on "Step 2", you will see a text editor and two buttons. "Continue without saving" and "Continue and Save". In the text editor you can write code for your project. When the "Continue and Save" button is clicked, it will give you a filename entry and will save the filename with your code to your project path. 
![Screenshot of Step 2](https://i.imgur.com/epPrxzs.png)  
When "Continue and Save" is clicked:  
![Image of step 2 - saving](https://i.imgur.com/Y2QfCa5.png)  
### Creating your setup.py
![Image of Step 3](https://i.imgur.com/nX62IOR.png)  
Now, to create your setup.py (the main reason this program was created).  
First, put the package name into the **first** entry.  
Second, put the package version into the **second** entry.  
Third, put the author of the package into the **third** entry.  
Forth, put the short description of the package into the **fourth** entry.  
Fifth, put the long description content type (the long description itself will be taken from README.md in the project 
    path) into the **fifth** entry (make this "text/markdown" if you are going to use GitHub Markdown in README.md).  
Sixth, put the link of the package into the **sixth** entry.  
Seventh, put the packages of the package into the **seventh** entry.  
Eighth, put the classifiers of the package into the **eighth** entry ([Click here for a list of classifiers](https://pypi.org/classifiers)).  
BOOM! You're done! Now click the "Create setup.py" button.  
### Uploading
Follow the instructions in step 4 to upload your project.
### Congrats
Congradulations! You've created your first package with JackkillianAutoPackager! How was it? Did you get any bugs? [Let us know!](https://github.com/Jackkillian/Jackkillian-Auto-Packager/issues/new)