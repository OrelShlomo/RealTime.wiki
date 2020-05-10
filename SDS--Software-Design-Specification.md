## Architecture Diagram
![WhatsApp Image 2020-05-07 at 13 58 14](https://user-images.githubusercontent.com/63199727/81290531-eae78600-9070-11ea-9c23-eb573139c3a9.jpeg)

***
## Class Diagrams
![WhatsApp Image 2020-05-06 at 21 35 57](https://user-images.githubusercontent.com/63199727/81290594-0357a080-9071-11ea-816c-f7439346f6b5.jpeg)
***

## Persistence
All the data will be saved on Firebase Database. Data store structure:
<ul>
  <li>/Job/ a table that stores all the jobs applications and their status and has the following attributes: <b>Job id</b>, employer name, company name, phone, email, job type, description and image.<br></li>
  <li>/Employee/ a table that stores all the employee users and their personal details and has the following attributes: <b>user id</b>, password, first name, last name, phone, email, birth-day , address, image, description and status.<br></li>
  <li>/Job-Employee/ a table that connects between the 2 tables “Jobs” and “Employee” and the table attributes are the keys attributes of those tables: <b>Job id</b> ,<b> user id</b>.</li>
</ul>  

all the files will be saved on Firebase Storage, Files store structure:
<ul>
  <li>/Images/ will store all the images that the users will upload to the website  </li>
</ul>
***