<table>
  <thead>
    <tr>
      <th>Scenario</th>
      <th>Preconditions</th>
      <th>Action</th>
      <th>Expected results</th>
      <th>Failure condition</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Registration for advertisers. Advertiser enters valid credentials.</td>
      <td>System is up and running</td>
      <td>User clicks on the register button</td>
      <td>User is redirected to the login page</td>
      <td>Incorrect or empty mandatory fields</td>
    </tr>
    <tr>
      <td>Registration for advertisers. Advertiser enters invalid credentials.</td>
      <td>Mandatory registration fields are empty or invalid</td>
      <td>-</td>
      <td>User cannot click on the register button</td>
      <td>System is not running</td>
    </tr>
    <tr>
      <td>Login. User enters valid credentials.</td>
      <td>System is up and running</td>
      <td>User clicks on the login button</td>
      <td>User is logged in and is redirected to the home page</td>
      <td>Invalid credentials</td>
    </tr>
    <tr>
      <td>Login. User enters invalid credentials.</td>
      <td>System is up and running and mandatory fields are empty or invalid</td>
      <td>-</td>
      <td>User cannot click on the login button</td>
      <td>Invalid credentials</td>
    </tr>
    <tr>
      <td>Advertisement offer creation.</td>
      <td>System is up and running and an advertiser is logged in</td>
      <td>Advertiser fills in the new offer form and clicks on the Create offer button</td>
      <td>New offer appears in the Browse offers page</td>
      <td>Invalid entered data</td>
    </tr>
    <tr>
      <td>Influencer bid creation.</td>
      <td>System is up and running and an influencer is logged in.</td>
      <td>Influencer fills in the bid form and clicks on the Create bid button</td>
      <td>New bid is created and user cannot create more bids</td>
      <td>Invalid entered data</td>
    </tr>
    <tr>
      <td>Offer assignment.</td>
      <td>System is up and running and an advertiser is logged in.</td>
      <td>Advertiser selects bids from the bid list and clicks on the Accept bids button</td>
      <td>Bids have new status ACCEPTED. Offer status is changed to ASSIGNED. Assigned users appear in the assigned user list visible to the advertiser. Offer is no longer displayed in the Browse offers page.</td>
      <td>Bid is already accepted</td>
    </tr>
  </tbody>
</table>