# 3.0 CREATING A TEST CASE SPECIFICATION
## 3.1 Introduction
The Test Automation Framework has been designed to be driven by Test Specifications written in template spreadsheets, and should be a familiar format to most QA Engineers. As such, it should be easy and quick to get started with the Framework. However, if further assistance is required please refer to Andy Perrett.

In this section, we will look first at the format of the Test Specification spreadsheet, expand on the functionality available and then work through an example of how to use it to design an automated test of a web page (Demo to be done by Andy Perrett).

The Test Specification template has two sections: Header data and a table of Test Steps.

 

 

Figure 2: An example Test Specification

## 3.2 Header Information
The Header data consists of:

 

Project Name                                                           The name of the project

Project_ID                                                                  The identifier for the project, if known

Sprint                                                                            The sprint in which the specification is being written
Test_ID                                                                         A unique identifier for the specification

Test_Description                                                   A brief, meaningful description of what is being tested

## 3.3 Test Steps
The Test Steps table has the following columns:

 

Test_Step - A unique, sequential number to reference each test step.

Test_Step_Description - A brief, meaningful description of the action required or the test being carried out in this step.

Test_Step_Function - This is a pre-defined list of functions available in the framework. These are described below. It is essential that only values from the pick-list are used.

Test_Step_Value – Most functions require one or two data values. In general, the first value is used to identify a particular element on a page. E.g. (Id or Xpath etc.)

Locator_Finder_Value - This is a pre-defined list of identifier methods used to specify what type of value is used in Test_Step_Value.

Test_Step_Value2 - A few functions require a second data value. This is usually an expected results value of a text item to compare against the value retrieved form the web app.

Locator_Finder_Value2 - This is a pre-defined list of identifier methods used to specify what type of value is used in Test_Step_Value2.

Screenshot - This is a flag to allow the user to specify if a screenshot is required for the test step

 

Note: Data fields underlined above are mandatory. The test specification will indicate the required values by highlighting the relevant cells green, when a Test_Step_Function is selected.

## 3.4 Test Step Functions
This section provides a brief description of each of the functions that can be used.

The aim with each function is to provide alternate methods of identifying an element, so that regardless of how a web page has been designed the framework user can select a function and have some confidence that it will work. This is still in development and there are opportunities for others in the team to get involved and enhance the functionality.

## 3.5 Ruby sWeb Functions
 3.5.1 Check_Box

**Data Values**

1 value – the Check Box identifier

**ID methods**

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

**Description**

This function checks that the specified check box exists on the page, if so Click it. A Pass will be returned if the box has been ‘clicked’; Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate

 

### 3.5.2 Check_Box_Data

**Data Values**

2 values – the data field identifier and its expected value

**ID methods**

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

**Description**

This function checks that specified data has been written in the specified data-entry field (if it exists on the page). If the data is written successfully, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.3 Check_Screen_Data

**Data Values**

1 value - the text to check for

**ID methods**

text

**Description**

This function checks that specified text exists on the displayed page. If the text exists, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 
### 3.5.4 Check_URL

Data Values

1 value – the URL to check for

ID methods

N/A

Description

This function checks that a particular page has opened by testing that a specified URL is the current one. .If the URL has been opened, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.5 Click_Button

Data Values

1 value – the identifier of the button

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

This function checks that a button exists on the page, if so Click It If the button has been clicked, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.6 List_All_Dropdown_Values

Data Values

1 value – the dropdown identifier

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

This function prints out all the items in the specified dropdown list (if it exists). If the dropdown exists, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.7 Open_URL

Data Values

1 value – the URL of the page to be opened

ID methods

n/a

Description

Open a specified web page using its URL. If the URL has been opened or not - a ‘Success’ or ‘Failure message will be displayed as appropriate. No Pass / Fail status will be returned as this is covered by the Check_URL function

 

### 3.5.8 Browser_Back

Data Values

n/a

ID methods

n/a

Description

Navigate to the previous page in browser history.

 

### 3.5.9 Browser_Forward

Data Values

n/a

ID methods

n/a

Description

Navigate to the previous page in browser history.

 

### 3.5.10 Browser_Refresh

Data Values

n/a

ID methods

n/a

Description

Refresh the current page and reload all web elements.

 

### 3.5.11 Browser_Quit

Data Values

n/a

ID methods

n/a

Description

Closes the current browser.

 

### 3.5.12 Capture_Alert

Data Values

n/a

ID methods

n/a

Description

Captures any alerts shown on screen if this function is selected from the spread sheet. 

 

### 3.5.13 Ping_Test

Data Values

1 value – the URL to be ‘Pinged’

ID methods

n/a

Description

Ping a url to check a web-site is available. ). If the URL ‘pings’ successfully, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.14 Select_Dropdown

Data Values

2 values – the dropdown identifier and the value to pick from the list

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

This function selects the specified drop-down list on the page, opens it and then selects the specified value from the list displayed. If the value has been successfully selected, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.15 Select_Link

Data Values

1 value – the link identifier

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

Check that the specified link is displayed on the current page, if so it will select the link has been successfully selected, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.16 Select_Image

Data Values

1 value – the Image identifier

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

Check that the specified lmage is displayed on the current page, if so it will select the Image has been successfully selected, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 
 

### 3.5.17 Write_Box_Data

Data Values

2 values – the data field identifier and the value to input

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

Check that the specified data field exists on the current page, if so enter the specified value. If the data has been successfully entered, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.18 Write_To_Editor

Data Values

3 values – the data field identifier, iframe of the editor window and the value to input

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

Check that the specified data field exists on the current page, if so enter the specified value. If the data has been successfully entered, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.19 Radio_Button

Data Values

1 value – the Radio Button identifier

ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

This function checks that the specified Radio Button exists on the page, if so select it. A Pass will be returned if the button has been selected; Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.20 IPause

Data Values

1 value – the number of seconds to wait

ID methods

N/A

Description

This function waits for a specified number of seconds before returning control to the user. A message will be displayed stating that a wait is occurring for the number of seconds specified.

 

### 3.5.21 Check_Browser_Title

Data Values

1 value - the browser title text to check for

ID methods

Text

Description

This function checks that specified browser title text exists on that page. If the browser title text exists, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.22 Click_H_Tag

Data Values

2 values - the data field identifier and the value to input

ID methods

Text

Description

This functions allows you to click on a H ref tag it doesnt matter what the h <number> is it will sort though all the numbers for you. If the H ref tag can be clicked on, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.23 Handle_Browser_Window

Data Values

1 value - the browser title text to check and to switch to.

ID methods

Text

Description

This function Navigates to the browser tab open using a specified browser title text and check that exists on that new page. If the browser title text exists it will navigate to user to that new page, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.24 Execute_System_Command

Data Values

1 value - A system command to execute on the system.

ID methods

Text

Description

This function allows the framework to run a system command i.e. run a script or a command from command line .i.e. 'ls -a'. If the Command can be executed, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

 

### 3.5.25 Check_Log_File

Data Values

3 values - A Text Value to search for, A file to seach in and the expected output text

ID methods

Text

Description

This function allows the framework to search for specific text in a file and output the value found. If the Command can be executed, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

## 3.6 Custom web functions

### 3.6.1 Insert_Value_Config

Data Values

3 values are required - value = ENV["#{value}"] i.e. ENV Variable to text to input in to text box.
The textbox field identifier and the Textbox id
ID methods

ID, Name, Value, XPath, Text, Index, Class, Title, CSS, Method, Action, Href, Src

Description

Check that the specified data field exists on the current page, if so enter the specified value. If the data has been successfully entered, a Pass will be returned; a Fail will be returned otherwise. A ‘Success’ or ‘Failure message will be displayed as appropriate.

