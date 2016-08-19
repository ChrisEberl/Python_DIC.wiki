# Run the PythonDIC software  
***
### **Download & Install Anaconda for Python 2.7 (64 Bits)**  
* <https://www.continuum.io/downloads>

### **Verify that required libraries are installed in Anaconda**  
* Open Anaconda Navigator and go to *Environments* tab
* Look for **matplotlib**, **numpy** and **pyside** in the installed libraries list
* If one is missing (*pyside* should be missing), go to non-installed libraries list and install it 

### **Download & Extract opencv library**  
* <http://opencv.org/downloads.html> to download
* Extract the downloaded file (Auto-extracting .exe archive)

### **Copy the cv2.pyd file**  
* **From:** `YourExtractedOpenCvFolder/build/python/2.7/x64/`
* **To:** `YourAnacondaFolder/Lib/site-packages/`

### **Change compatibility options for pythonw.exe**  
* Right-click > Properties on: `YourAnacondaFolder/pythonw.exe`
* Go to Compatibility tab and check "*Run this program as an administrator*”

### **Start DIC.py from Python_DIC**  
* Right-click on: *`DIC.py` > Open with*
* Chose pythonw.exe in `YourAnacondaFolder` as default program