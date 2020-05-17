## Architecture Diagram
![WhatsApp Image 2020-05-10 at 10 31 17](https://user-images.githubusercontent.com/63199727/81537827-77968a80-9376-11ea-9b54-1f785fc9bc1d.jpeg)

***
## Class Diagrams
![WhatsApp Image 2020-05-06 at 21 35 57](https://user-images.githubusercontent.com/63199727/81290594-0357a080-9071-11ea-816c-f7439346f6b5.jpeg)
***

## Persistence
All the data will be saved on Firebase Database. Data store structure:
<ul>
  <li>/Job/ a table that stores all the jobs applications and their status and has the following attributes: <b>Job id</b>, <b>email</b>,employer name, company name, phone, job type, description and image.<br></li>
  <li>/Employee/ a table that stores all the employee users and their personal details and has the following attributes: <b>user id</b>, password, first name, last name, phone, email, birth-day , address, image, description and status.<br></li>
  <li>/Job-Employee/ a table that connects between the 2 tables “Jobs” and “Employee” and the table attributes are the keys attributes of those tables: <b>Job id</b> ,<b> user id</b>.</li>
  <li>/Employer/ a table that stores employer details and has the following attributes: first name,last name, phone, <b>email</b>, how you found us,company name,job type, employment length and status</li>
</ul>  

All the files will be saved on Firebase Storage, Files store structure:
<ul>
  <li>/Images/ will store all the images that the users will upload to the website  </li>
</ul>
