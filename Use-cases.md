#[Use Cases in Excel](https://docs.google.com/spreadsheets/d/1L2JlRF1Qyvrmm8HWkg4bHe_2bhgwXAl546AeLaOwieU/edit#gid=1549898800)


<table>
  <tr>
    <td><b>Use Case ID</b></td>
    <td>UC-1</td>
    <td><b>Use Case name</b></td>
    <td>RiderRequestsNewRide</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Ride request between two locations is created and associated with user.</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Rider chooses to create ride request</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Rider knows the two locations</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Ride request appears and is active in Rider's requests</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System prompts Rider for two locations
                <br>2. Rider submits two locations
                <br>3. System prompts Rider for a description
                <br>4. Rider submits a description (Optional)
                <br>5. System provides estimate of trip
                <br>6. Rider confirms/submits estimate for trip
                <br>7. System saves new request</td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">2   Locations are too far apart, or inaccessible from each other
                <br>2.1 System returns to step 1
                <br>4   Description too long
                <br>4.1 System prompts user to shorten description
                <br>4.2 User complies
                <br>4.3 System returns to step 4
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Map API or map geo-location
                <br>Offline requests will be made once reconnected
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
                <br>US 08.03.01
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
    <td>ViewCurrentRequests</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (primary), Rider, Driver</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">View all currently open ride requests for a User</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User chooses ViewRequests option</td>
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
    <td colspan="3">1. System displays all ride requests and driver acceptances associated with user
                <br>2. User selects to view start and end locations
                <br>3. System displays ride start and end locations on a map</td>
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
    <td colspan="3">US 01.02.01
                <br>US 02.01.01
                <br>US 10.02.01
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
    <td>CancelCurrentRequest</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Rider successfully cancels ride request</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Rider selects CancelRequest for a ride request</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">The ride request exists and is open</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Ride request is cancelled and removed from Rider's requests'</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System prompts for confirmation from user
                <br>2. User confirms cancellation
                <br>3. Ride request is removed from system.</td>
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
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">UC-2 ViewCurrentRequests</td>
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.04.01</td>
  </tr>
  <tr>
    <td><b>Notes</b></td>
    <td colspan="3">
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
    <td>ContactRequestDriver</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary), Driver</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Rider contacts Driver successfully</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Rider selects ContactDriver</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Ride request exists and has been accepted by Driver</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Rider successfully contacts Driver</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System provides Rider with Driver contact information
                <br>2. Rider selects phone method
                <br>3. System redirects to call app.</td>
  </tr>
  <tr>
    <td><b>Alternative Flow</b></td>
    <td colspan="3">1. System provides Rider with Driver contact information
                <br>2. Rider selects email method
                <br>3. System redirects to email app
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
    <td colspan="3">App permissions to use call or email functionality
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
    <td colspan="3">US 01.05.01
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
    <td>ConfirmDriverAcceptance</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary), Driver</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Rider confirms Driver for the ride request.</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Rider views the available request acceptances for a ride request and confirms one Driver</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Ride request exists and is open and there are Driver acceptances for the request</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">One Driver is selected for ride request and request is closed.</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System closes the request
                <br>2. System sends notification to the Driver of confirmation</td>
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
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">UC-2 ViewCurrentRequests
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.08.01
                <br>US 05.04.01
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
    <td>UC-6</td>
    <td><b>Use Case name</b></td>
    <td>ConfirmCompletionOfRequest</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary), Driver</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Rider confirms completion of request and payment is enabled</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Ride selects CompleteRequest/td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Ride request is closed and the rider has taken the trip</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Payment is enabled for the request.</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System marks the request as complete
                <br>2. System prompts User for payment details</td>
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
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">UC-2 ViewCurrentRequests
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 01.07.01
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
    <td>ViewProfile</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">User views contact information of a given username</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User selects a username on the screen</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Username exists in the system</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">User contact information is displayed for the username</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System displays username and contact information</td>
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
    <td colspan="3"> Viewable offline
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
    <td colspan="3">US 03.03.01
                <br>US 08.02.01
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
    <td>EditSelfProfile</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">User (primary)</td>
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
                <br>5. System returns to Step 1.</td>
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
    <td colspan="3"> UC-7 ViewProfile
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 03.01.01
                <br>US 03.02.01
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
    <td>SearchForOpenRequests</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Driver (primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Drivr finds open ride requests</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Driver selects Search</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Driver knows geo-location or search keyword</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">On success, matchin open requests are displayed</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System prompts for Driver for search term
                <br>2. Driver submits geo-location or search keyword
                <br>3. System lists matching ride requests</td>
  </tr>
  <tr>
    <td><b>Exceptions</b></td>
    <td colspan="3">3   There are no matching ride requests
                <br>3.1 System goes back to step 1
  </tr>
  <tr>
    <td><b>Qualities</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Constraints</b></td>
    <td colspan="3">Map API or map-geolocation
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
    <td colspan="3">US 04.01.01
                <br>US 04.02.01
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
    <td>UC-10</td>
    <td><b>Use Case name</b></td>
    <td>DriverAcceptsRequest</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Driver (primary), Rider</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Driver accepts a ride requestr</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Driver selects AcceptRequest</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Driver agrees with terms of existing request and selects it </td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Ride request status is changed to pending</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System changes ride request status to pending
                <br>2. System sends Rider acceptance notification</td>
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
    <td colspan="3">US 05.01.01
                <br>US 01.03.01
                <br>US 08.04.01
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
    <td>UC-11</td>
    <td><b>Use Case name</b></td>
    <td>ViewAcceptedRequest</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Driver (primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Driver views a list of requests that they accepted and the status of the requests</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Driver selects ViewAccepted</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Driver is shown a list of descriptions and locations for accepted requests</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System displays list of accepted ride requests</td>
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
    <td colspan="3"> Viewable offline
  </tr>
  <tr>
    <td><b>Includes</b></td>
    <td colspan="3">
  </tr>
  <tr>
    <td><b>Extends</b></td>
    <td colspan="3">UC-2 ViewCurrentRequests
  </tr>
  <tr>
    <td><b>Related Artifacts</b></td>
    <td colspan="3">US 05.03.01
                <br>US 05.02.01
                <br>US 08.01.01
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
    <td>ViewCarDetails</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary), Driver</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">View description of the driver's vehicle</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Need to be in open request tab.</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Display vehicle information along with driver information</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User has pending request (in open request tab)
                <br>2. User selects the pending request
                <br>3. System displays a list of drivers who accepted the request
                <br>4. User click on one of the driver
                <br>5. System displays driver's vehicle info along with other info</td>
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
    <td colspan="3">US 1.09.01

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
    <td>EditCarDetails</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Driver (primary), Rider</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Driver edit description of vehicle</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User selects EditProfile</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Login in</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Car information displayed</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. System displays vehicle information under user and contact information
                <br>2. User selects Edit
                <br>3. System displays ride start and end locations on a map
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
    <td colspan="3">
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
    <td colspan="3">US 1.09.01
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
    <td>PriceEstimate</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (Primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Rider can estimate the price of a ride based upon distance</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">User click "Set Route"</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Select start and destination on the map</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">System displays price estimation along with start and destination</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User click destination and start on map
                <br>2. User click "Set Route"
                <br>3. System displays price estimation along with start and destination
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
    <td colspan="3">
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
    <td>SeeAddress</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Driver (Primary), Rider</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Driver can see addresses (start and end) of requests</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Driver click search open requests</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Select search open request</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">System displays the requests</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. User click search open requests</td>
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
    <td colspan="3">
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
    <td>SearchByAddress</td>
  </tr>
  <tr>
    <td><b>Participating Actors</b></td>
    <td colspan="3">Rider (primary)</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td colspan="3">Rider can search by address or nearby an address</td>
  </tr>
  <tr>
    <td><b>Trigger</b></td>
    <td colspan="3">Rider click text input on top of the map</td>
  </tr>
  <tr>
    <td><b>Precondition</b></td>
    <td colspan="3">Login</td>
  </tr>
  <tr>
    <td><b>Postcondition</b></td>
    <td colspan="3">Display pins on the map of the location where the user searched</td>
  </tr>
  <tr>
    <td><b>Basic Flow</b></td>
    <td colspan="3">1. Rider click text input on top of the map</td>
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
    <td colspan="3">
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