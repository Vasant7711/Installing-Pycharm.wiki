# Welcome to the Installing-Pycharm wiki!

Python	https://www.python.org/downloads/
Pycharm	https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=windows&code=PCC
chromeDriver	https://chromedriver.storage.googleapis.com/index.html?path=93.0.4577.15/

## Installation process : 
# Step 1 : Download python from above link and Install it.
## Step 2 : Download Pycharm from above link and install it.
### Step 3 : Download the chrome driver but extract to the project folder after creating any project.
        Note : If you are facing any issues about chrome driver download the geckodriver for Firefox browser. Process is same as chrome driver.

### Problems faced after installation :
1. Robot command not detected in Pycharm IDE so after installing Pycharm install plugin of Robot Framework.
   Steps : Go to FIle >> Plugins >> Search Valerio Angeleni >> Install.
2. Installing Selenium Library.
   Steps : Go to terminal of pycharm  type: pip install --upgrade robotframework-seleniumlibrary.It will automatically install the Selenium updated 
   version.
      Note : If pip couldn't install selenium library upgrade pip first by using command on terminal : pip upgrade
3. Driver of browser on which you want to run the test cases check the driver version of browser and browser version if they both are same then only test 
   cases are executed.
   Note : Driver.exe file should be in the location of your project folder. If still the browser not running the test cases the driver.exe file copy 
   paste it to the path of your computer : c:/Program files(x86)/Google/Chrome.
  
