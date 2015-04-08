**Product Name**: Shiley School of Engineering Disciplines.

**Team Members**: Stephen Robinson, Matthew Farr, Chandler Underwood.

### Setup Information

1. Open your browser of choice and visit the URL http://sudobash1.github.io/neat/

### Tests

**Test Case Number**: G-2-00.

**Author**: Chandler Underwood.

**Name**: "Functional Tabs"

**Purpose**: This tests verifies that the tab switching feature of our visualization is working.

**Precondition**: The computer is turned on, has a network connection, and the Google Chrome browser is installed.

**Steps**: 

1. Visit http://sudobash1.github.io/neat/
2. Observe the graph, all 4 majors should be charted in different colors. Note the two tabs at the top of the web page.
3. Select the "CS Student and Faculty over time" tab at the top of the page.


**Postcondition**: The browser displays a new view that shows the text "Nothing to see here! Move along...". 

----

**Test Case Number**: G-2-01.

**Author**: Chandler Underwood.

**Name**: "Consistent Major Colors"

**Purpose**: This tests verifies that the different majors are being charted in their own respective color, no matter which majors are currently selected or deselected.

**Precondition**: The computer is turned on, has a network connection, and the Google Chrome browser is installed.

**Steps**: 

1. Visit http://sudobash1.github.io/neat/
2. Make sure the "CS & EGR Enrollment over time" tab is selected at the top of the page.
3. Observe the graph, all 4 majors should be charted in different colors. Note the current colors that each major is graphed in.
4. Deselect Computer Science, Mechanical Engineering, and Electrical Engineering.


**Postcondition**: Civil Engineering should remain graphed in Gray. This test may be repeated for any major to check that each major is only graphed in one color, no matter the order it is added or removed from the graph. EE is green, CS is blue, and ME is red.
 
----


**Test Case Number**: G-2-02.

**Author**: Chandler Underwood.

**Name**: "Fixed Y-axis Range"

**Purpose**: This tests verifies that the range of the Y-Axis is a fixed value. This is so that when majors are taken off the graph, the axis does not change size and skew the graph.

**Precondition**: The computer is turned on, has a network connection, and the Google Chrome browser is installed.

**Steps**: 

1. Visit http://sudobash1.github.io/neat/
2. Make sure the "CS & EGR enrollment over time" tab is selected at the top of the page.
3. Observe the graph, all 4 majors should be charted in different colors. Note the max Y-Axis value of 280.
4. Deselect any majors of your choice.


**Postcondition**: The Y-Axis' max value is still 280.