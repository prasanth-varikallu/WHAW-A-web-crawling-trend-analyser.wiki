WHAW – A WEB CRAWLING TREND ANALYZER




Final Project Report
December 2015




Authors
Naresh Nelavalli, Prasanth Varikallu




Professor
Dr. Thomas Way



Course
CSC 8000
 Fundamentals of Algorithms and Data Structures





Villanova University
800 Lancaster Avenue,
Villanova, PA-19085
www1.villanova.edu




Title: WHAW - (What’s happening around the Web)
Description: This application is designed to use web crawling and show what’s trending in the news or any set of websites in particular. The application is written entirely in Java. Various third party libraries were utilized for key operations such as fetching the webpages (JSoup), creating the tag cloud (Opencloud). The application incorporates features such as:
•	Crawling the webpages until a certain depth
•	GUI features from the Swing and JavaFX libraries
•	Java Collections such as Hash sets, Linked Lists, Dictionaries, and Array Lists to store and manage data from the crawled websites.
•	Tag cloud from the words obtained from the analysis of text obtained from the crawled webpages.
•	Web links from the words in the tag cloud to the corresponding website.
Design:
 

WebSpider.java – This is the class with the main method. It utilizes the JavaFX library to create a GUI prompt window. This is the user prompt for starting webpage and depth to crawl. It also uses CSS to style the window. 

Spider.java – This class acts as a controller for the crawl. It contains the dictionaries PagestoVisit and PagesVisited, which hold the details of the websites that needed to be crawled and that are already crawled.
Crawler.java – This class does the actual crawling. The getLinks method returns the links present in the current website. The crawl method checks for the validity of the URL and returns its status as a Boolean value.
SubjectDetector.java – This class performs the text analysis. The AnalyseText method uses the stopwords class and analyses the text. It returns the high frequency words from the given webpage. It uses DataHolder class object to consolidate the final word list for the tag cloud.
SortOutput.java – This class takes the data from the DataHolder object, sorts them, and returns the top 100 words.
OpenCloud.java – This class creates the GUI for the tag cloud and displays the consolidated top words in the window. The words are clickable and they point to the corresponding web links. When the user clicks on the link, a browser opens the respective webpage.
 
Step-by-Step Instructions to Compile and Run: 
1.	The external jar files jsoup, opencloud, javafx should be added to the BuildPath within Eclipse (Project -> Properties -> Java Build Path -> Add External Jars).
2.	From Eclipse, run the program from WebSpider.java. It contains the main method.
3.	When the dialog box prompts for input, enter the input in the following way:

 
4.	Next the tag cloud window is generated with the trending words. Click on the word to get the source links for that particular word.
 
 
 
 
5.	When a web link is clicked, it would navigate to the respective website in a default web browser where additional information about the topic can be discovered.
Topics Covered from the Semester:
•	Java Collections
•	Java Swing GUI components
•	Class Inheritance
•	Method Overriding
       
Enhancements:
•	Applying JavaFX libraries to all GUI components as they are more visually appealing.
•	Building a customized web browser to navigate the web links obtained from the words.
•	Renaming the web links appropriately, taking the subject and website title into consideration. 

References:
•	How to make a simple web crawler in Java, http://www.netinstructions.com/how-to-make-a-simple-web-crawler-in-java/
•	JavaFX 2: Create Nice Login Form, http://zoranpavlovic.blogspot.com/2012/05/javafx-2-create-nice-login-form.html
•	Stop Words List, http://www.programcreek.com/java-api-examples/index.php?example_code_path=weka-weka.core-Stopwords.java
