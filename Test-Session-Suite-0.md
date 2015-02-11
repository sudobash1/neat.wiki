**Product Name**: Shiley School of Engineering Disciplines.

**Team Members**: Stephen Robinson, Matthew Farr, Chandler Underwood.

### Setup Information

1. Visit the repository for the project located at: https://github.com/sudobash1/cs441-disciplines.
1. Click on the button marked "Download zip" located in the bottom right corner of the repository page.
1. Unzip the file, 'cs441-disciplines-master.zip' downloaded in the previous step at a location of your choice. The chosen location shall be referred to as ~ from now on.

### Tests

**Test Case Number**: G-0-00.

**Author**: Chandler Underwood.

**Name**: "Does the data exist?"

**Purpose**: This tests verifies that the data used in our visualization is online and available.

**Precondition**: The computer is turned on, has a network connection, and the Google Chrome browser is installed.

**Steps**: 

1. Open the Google Chrome Browser. 
1. From the browser, visit: https://www.google.com/fusiontables/DataSource?docid=19OmeFKjr6yVPNLqJn8it05u-uvTD1ggKjDxfJYpd#rows:id=1. The browser should display: ![The Shiley Disciplines Google Fusion Table](https://photos-6.dropbox.com/t/2/AAB1ewpkcYTbIW6R5sfTZ2fs-BkjpCXIJt1xer7-44cy9A/12/165191029/png/1024x768/3/1423425600/0/2/Fusion%20Table%20Screengrab.png/CPW64k4gASACIAMoASgC/ozADrXTI8VI-tqbEKiFCXUa0i1QmDMlLjRMZgTJQTiY)


**Postcondition**: The browser displays the Google Fusion Table storing the data used for the product. Affirm that there are columns for; Year, CS, EE, ME, and CE. NOTE: The number of rows of data is subject to change by the time of Test Session 0.

----

**Test Case Number**: G-0-01.

**Author**: Chandler Underwood.

**Name**: "Line Chart Test"

**Purpose**: This test verifies that the project contains a simple HTML file and JavaScript file that query the fusion table and display a line chart using the data. Note that this data is not final and simply a placeholder until the real data is procured from Dr. VanDeGrift and Dr. Vegdahl.

**Precondition**: The computer is turned on, has Google Chrome installed, has an active connection to the internet.

**Steps**: 

1. Open the file ~/index.html in the Google Chrome browser. The following chart should be displayed: ![An Example Line Chart](https://dl-web.dropbox.com/get/Software%20Engineering%20Project/Line%20Chart%20Example.png?_subject_uid=165191029&w=AAAaJQbV4d_HlOh2t2xBcfv6deTEh7584NTKLL5i_MeIIA)

2. Hovering over a point on the line chart that matches up with a date on the x-axis a callout box will appear with a date and a number of degrees.

**Postcondition**: Any of the data points shown in callout boxes from the last step may be cross referenced with the Fusion Table from the first test to make sure all of the data is valid and matching with the database.

----