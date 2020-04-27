## Job Candidate

<table>
    <thead>
        <tr>
            <th colspan=2 >Sign Up</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Sign Up</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >Jobseekers will fill in their details and submit a request for approval</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >The jobseekers</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >The jobseeker will fill in his details → press submit</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >His registration request will enter the waiting list in the database</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan=2 >Log In</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Log in</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >The jobseeker will enter his username and password and press submit in order to enter his account</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >The jobseeker</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >The jobseeker must have an account</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >The jobseeker will enter his username and password → press submit → the system will enter him to his account</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >The jobseeker will enter wrong username and password → press submit → the system will tell him to try again</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The system will enter him to his account</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan=2 >Search For A Job</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Search For A Job</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >The jobseeker will enter a page with jobs offers, each job will have specific details about it</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >The Jobseeker</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >The jobseeker must be logged in and verified by the admin </td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >The jobseeker enter ‘Search for a job’ page → he will roll up and down to search for job that fits him → press Apply to the job he wants</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The jobseeker will enter to ‘apply for a job’ page</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan=2 >Apply For A Job</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Apply For A Job</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >The jobseeker will enter a page of the job application he chose, in this page he will have to fill his personal relevant details and apply for the job, his application will transfer to the employer.</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >The Jobseeker</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >The jobseeker chose the specific at ‘search for job’ page </td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >The jobseeker get to a page to insert details and fill them as required and press submit → the details will transfer to the employer and the jobseeker gets to a screen with success message</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >1. The jobseeker inserts wrong/incomplete details and press submit → he will return to the same page with notes which fields he needs to fix
<br>2. The jobseeker click back to previous page and so it does
</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The job seeker will return to the search for a job page, and the job status will be saved in his account</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan=2 >Watch Job Application</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Watch Job Application</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >The jobseeker can watch and manage the job applications that he applied.
He can cancel the application or see its status.
</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >Jobseeker</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >The jobseeker applied for at least one job application</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >The jobseeker click on the main page ‘watch job applications’ → he click the specific job he wants to watch from the list of his applications → he able to see all the details, if he click ‘cancel application’ he will no longer will be applied for this job, and the employer will receive a message about it.</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >The jobseeker just wants to see the application status, and click ‘back to main page’ to return to the main page.</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >If he canceled the application, then the employer will get the message</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan=2 >Edit Profile</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Edit Profile</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >Registered users will be able to edit their profile: change their image / password and edit their details. </td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >Job candidate</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >The user is signed-in to the account</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >User signing-in → clicking the "edit profile" button → changing information → clicking "Save changes" </td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The changes will be saved to the database</td>
        </tr>
    </tbody>
</table>

## Employer
<table>
    <thead>
        <tr>
            <th colspan=2 >Post A Job</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Post A Job</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >The employer will post a new job offer</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >Employer, Admin</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >Employer post a new job → the admin will be notified of the new posted job → the admin will approved the job → the job will be displayed on the appropriate page → the employer will get an approval email</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Employer post a new job → the admin will be notified of the new posted job → the admin will denied the job → the employer will get an email with the reason for denying </td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The new job will be displayed on the appropriate page and will be saved to the database</td>
        </tr>
    </tbody>
</table>


## Admin
<table>
    <thead>
        <tr>
            <th colspan=2 >Log In</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Log In</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >The admin will enter his username and password and press the 'Submit' button in order to log in</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >Admin</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >The admin must have an account</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >The admin will enter his username and password → press 'Submit' → validation → entering the admin panel</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Username/password not valid → error massage</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The admin logged-in to his panel successfully </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan=2 >Manage Jobs</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Manage Jobs</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >Approving, adding, removing and editing jobs</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >Admin</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >Admin must be logged-in</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >A → B → C → D</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The changes will be saved to the database</td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th colspan=2 >Manage Users</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td ><b>Name<b></td>
            <td >Manage Users</td>
        </tr>
        <tr>
            <td ><b>Brief Description<b></td>
            <td >Adding, removing and editing users and all of their features</td>
        </tr>
        <tr>
            <td ><b>Actors<b></td>
            <td >Admin</td>
        </tr>
        <tr>
            <td ><b>Preconditions<b></td>
            <td >Admin must be logged-in</td>
        </tr>
        <tr>
            <td ><b>Basic Flow<b></td>
            <td >A → B → C → D</td>
        </tr>
        <tr>
            <td ><b>Alternate Flows<b></td>
            <td >Non</td>
        </tr>
        <tr>
            <td ><b>Post Conditions<b></td>
            <td >The changes will be saved to the database</td>
        </tr>
    </tbody>
</table>

