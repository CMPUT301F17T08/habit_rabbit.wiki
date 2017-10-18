
<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-1</td>
    <td><b>Use Case name</b></td>
    <td>ParticipantAddNewHabits</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Add a new habit successfully </td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit the add button </td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">User know what the habit will be added </td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">The new habit is added and all other informations are stored </td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System prompts a new window after user hited the add button
                <br>2. User add the habit, title, reason, and date to start 
                <br>3. User hit the save button after finish editing
                <br>4. The system save the new habit.  </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">1.  The title or the start date is empty
                <br>1.1 System ask user to enter the missed information 
                <br>2. Reason or title too long
                <br>2.1 System prompts user to shorten reason
                <br>2.2 User complies
                <br>2.3 System returns to step 2
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Offline requests will be made once reconnected
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.01.01
                <br>US 01.06.01
                <br>US 07.01.01
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>



<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-2</td>
    <td><b>Use Case name</b></td>
    <td>ParticipantViewAHabit</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User successfully view the habit he selected</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit View button</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">All open requests for User are displayed</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System displays all information requests 
                <br>2. User selects to view the habit 
                <br>3. System displays th habit and it's detail 
              </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.03.01
                <br>US 02.04.01
              
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-3</td>
    <td><b>Use Case name</b></td>
    <td>ParticipantEditAHabit</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User successfully edit a habit</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit the edit button</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">The habit user selected exists</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Habit information update successfully.</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System displays habit list 
                <br>2. User selects the habit and hit Edit 
                <br>3. System prompts User for changes 
                <br>4. User enters changes to information and selects Save
                <br>5. System returns to Step 1
 </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">1.Offline requests will be made once reconnected
                <br>2. Hbait name must be unique


  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.04.01 
                <br>US 02.05.01 
                <br>US 07.01.01
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>
<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-4</td>
    <td><b>Use Case name</b></td>
    <td>ParticipantDeleteAHabit</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User successfully delete a habit</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit the delete button</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">The habit exist</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">The habit is deleted and removed from the list</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System prompts for confirmation from user 
                <br>2. User confirms to delete 
                <br>3. Habit is removed from list 
              </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3"> 

  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Offline requests will be made once reconnected
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">UC-2 ParticipantViewAHabit
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.05.01 
                <br>US 02.06.01 
                <br>US 07.01.01
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>
<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-5</td>
    <td><b>Use Case name</b></td>
    <td>ViewTodayToDoList</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User(Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User see his today Todo list successfully</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Uer open the app and the first page successfully loaded </td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Display the Today todo list</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User open the app.
                <br>2. System prompts the todo list
              </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">1.  User didn't enter any data before, no today todo list to show

  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.07.01
                <br>
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-6</td>
    <td><b>Use Case name</b></td>
    <td>AddHabitEvent</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User add a new habit event successflly</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit the add habit event button</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Have done a habit as planned </td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Add a new event successfully</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User hit the add event button
                <br>2. System prompts the window for user to enetr information
                <br>3. User enter the title, date comment(optimal), attach a loaction information(optimal) and photograph(optimal) for that event
                <br>4. User hit save to save the event
              </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">1. User didn't enter the title or date
                <br>1.1 System shows error and ask user to enter the title
                <br>2. Comment too long
                <br>2.1 System prompts user to shorten reason
                <br>2.2 User complies
                <br>2.3 System returns to step 2
                <br>3. Photographic image is excess 65536 bytes
                <br>3.1 System prompts user to reupload the image 
                <br>3.2 User complies
                <br>3.3 System returns to step 3
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 02.01.01
                <br>US 02.02.01
                <br>US 02.03.01
                <br>US 02.07.01
                <br>US 06.01.01

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-7</td>
    <td><b>Use Case name</b></td>
    <td>EditSelfProfile</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User makes changes to username and/or contact information</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User selects EditProfile</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">User information displayed.</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System displays ausername and contact information
                <br>2. User selects Edit
                <br>3. System prompts User for changes
                <br>4. User enters changes to information and selects Save
                <br>5. System returns to Step 1</td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Username must be unique
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3"> 
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 03.01.01
                
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-8</td>
    <td><b>Use Case name</b></td>
    <td>FilterTheHistory</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Filt the history successfully</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit the Filter button</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">There is some habit histories in the list</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Display the filtered list</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User hit the Filter button
                <br>2. User select the condition(by types or comment or location)
                <br>3. System will filt the list based on the condition user selected
                <br>4. Display the filtered list
              </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">1. The condition is not achievable
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 04.02.01
                <br> US 04.03.01
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>


<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-9</td>
    <td><b>Use Case name</b></td>
    <td>SendFollowRequest</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User send the request (Primary), User get the request</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">The request is accepted/denied</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User send the request</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">User agrees with terms of existing request and selects it</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Ride request status is changed to pending</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System changes the request status to pending 
                <br>2. System sends the other user acceptance notification
                 </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Offline acceptances will be sent once reconnected
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 05.01.01
                <br> US 05.02.01
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">Notification bar may be extra work. Consider notifications in-app
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-10</td>
    <td><b>Use Case name</b></td>
    <td>ViewList</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User view as a list the habit statuses of the participants he is following, ordered by participant identifier then habit title</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User get into the page of the person he granted to follow and see the list successfully</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Display the list of habit status</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User select the person
                <br>2. System displays list of habit
                 </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Viewable offline
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 05.03.01 
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-11</td>
    <td><b>Use Case name</b></td>
    <td>HighlightEvents</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">The habit event that meet the conditions are successfully highlighted</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User hit the highlight button</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">The events are highlighted</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User hit the button
                <br>2. System get the current location of the user
                <br>3. System get all events of the person the user following 
                <br>4. System collect all the events
                <br>5. System display the list
                 </td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">1. The GPS function is disabled on user's phone 
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Map API or map-geolocation
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 06.04.01

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-12</td>
    <td><b>Use Case name</b></td>
    <td>ShowSchedual</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Show the habit plan for what days of the week it should regularly occur.</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User slected to show the plan </td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">User already have the detailed habit and plan</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Show the plan</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User select the plan 
                <br>2. System set up in add a habit or edit habit
                <br>3. System show up on schedule 
           </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">UC-1
    				<br> UC-2
    				<br> UC-3

  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 01.02.01

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-13</td>
    <td><b>Use Case name</b></td>
    <td>CheckStatus</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Show the statistical status of each habit</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User select to show the status</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Habit exists</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">All statistical status show up</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User select a habit to show the static 
                <br>2.  System gather the data for that habit  
                <br>3. System show the status 
           </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3"> UC-2


  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 01.08.01

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>



<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-14</td>
    <td><b>Use Case name</b></td>
    <td>ViewSortedList</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">System successfully display the sorted habit list </td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User select to show the sorted habit list </td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">User has an associated account with number of habits</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">A sorted habit history list will display</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User select to show the list 
                <br>2. System sort the list by history 
                <br>3. System show the sorted list 
           </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3"> UC-2


  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 04.01.01
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>



<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-14</td>
    <td><b>Use Case name</b></td>
    <td>ViewMap</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">To view locations of a habit</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User selects view map (from sorted history or from the follwer)</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">The habit has the location information </td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Display the map</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User select the habit which he wants to see the loaction 
                <br>2. System gather the location information
                <br>3. System display the gatered information on map
           </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3"> UC-8
    				<br>UC-10


  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 06.02.01
					<br>US 06.03.01

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>



<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-15</td>
    <td><b>Use Case name</b></td>
    <td></td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. 
                <br>2.  
                <br>3. 
           </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">


  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>



<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-16</td>
    <td><b>Use Case name</b></td>
    <td>WowFactor</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">To nitify user when the goal is done</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">The habot goal is done</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">User has a todo goal in his plan</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">The goal is done</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User starts working on the goal
                <br>2. System detected user is working on the specific goal
                <br>3. When it's done, show the "Wow" factor
           </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">
                
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">
                <br>
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">


  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3"> US 

  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Open Issues</b></td>
    <td colspan="3">
  </tr>
</table>

