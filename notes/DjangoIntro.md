## Djando 

- makes it easier to create websites using python
- python framework
- comes with ready-to-use features like login systme, database connection & CRUD operations

It follows MVT design pattern 

##### Model

- the data you want to represent 
- the data is delivered as an ==Object Relational Mapping== , which makes it eaiser to communicate with the database without having to write complex SQL statements.
- usually located in a file called models.py

##### View

- a function or method that takes http requests as arguments, imports the relevant models and finds what data to send to the template, and returns the final result.
- usually located in a file called views.py

##### Template 

- a file where you describe how the results should be presented
- often html files, describing the layout of the web page

#### URLs

- django also provides a way to navigate around the different pages in a website
- done in a file called urls.py

##### So, What is Going On?
When you have installed Django and created your first Django web application, and the browser requests the URL, this is basically what happens:

- Django receives the URL, checks the urls.py file, and calls the view that matches the URL.
- The view, located in views.py, checks for relevant models.
- The models are imported from the models.py file.
- The view then sends the data to a specified template in the template folder.
- The template contains HTML and Django tags, and with the data it returns finished HTML content back to the browser.

