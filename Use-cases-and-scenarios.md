## Use-cases
### Application use-case
<div align="center">[[images/main_use_case.png]]</div>

### User management
<div align="center">[[images/Manage users.png]]</div>

### Advertisement management
<div align="center">[[images/Manage advertisements.png]]</div>

## Scenarios
<table>
  <tr>
    <th>What</th>
    <td>Scenario 1: <b>Advertisement happy flow</b></td>
  </tr>
  <tr>
    <th>Why</th>
    <td><b>Practical goal:</b> Create, complete and publish an advertisement using the Ader platform</td>
  </tr>
  <tr>
    <th>Where</th>
    <td><b>Environment:</b> User and advertiser's Web browsers connected to the internet</td>
  </tr>
  <tr>
    <th>Who</th>
    <td>
      <b>User:</b> An authenticated user<br>
      <b>Advertiser:</b> An authenticated advertiser
    </td>
  </tr>
  <tr>
    <th>When</th>
    <td>The advertiser created an offer, the user bid on it, and the advertiser accepted</td>
  </tr>
  <tr>
    <th>How</th>
    <td>
      <b>Offer creation:</b> Advertiser creates an advertisement offer<br><br>
      <b>Offer acceptance:</b> Users bid on the given advertisement offer within the bidding time limit, and the advertiser accepts the user(s) which they consider capable of accomplishing the task<br><br>
      <b>Advertisement creation:</b> User completes the task before the offer deadline and uploads it to the platform for review<br><br>
      <b>Advertisement acceptance:</b> Advertiser approves the created advertisement<br><br>
      <b>Advertisement posting:</b> User posts the advertisement on social-media websites
    </td>
  </tr>
</table>

<hr>

<table>
  <tr>
    <th>What</th>
    <td>Scenario 2: <b>Advertisement offer expired</b></td>
  </tr>
  <tr>
    <th>Why</th>
    <td><b>Practical goal:</b> Preview the flow in case of an expired advertisement offer</td>
  </tr>
  <tr>
    <th>Where</th>
    <td><b>Environment:</b> User and advertiser's Web browsers connected to the internet</td>
  </tr>
  <tr>
    <th>Who</th>
    <td>
      <b>User:</b> An authenticated user<br>
      <b>Advertiser:</b> An authenticated advertiser
    </td>
  </tr>
  <tr>
    <th>When</th>
    <td>The advertiser created an offer, the user bid on it, the advertiser accepted but the user did not complete the assignment in the agreed time</td>
  </tr>
  <tr>
    <th>How</th>
    <td>
      <b>Offer creation:</b> Advertiser creates an advertisement offer<br><br>
      <b>Offer acceptance:</b> Users bid on the given advertisement offer within the bidding time limit, and the advertiser accepts the user(s) which they consider capable of accomplishing the task<br><br>
      <b>Advertisement creation:</b> User does not complete the task before the offer deadline and the offer expires<br><br>
      <b>Failed assignment:</b> The advertiser decides if the offer has to be closed, the deadline extended for the currently assigned user or if another user has to be assigned
    </td>
  </tr>
</table>

<hr>

<table>
  <tr>
    <th>What</th>
    <td>Scenario 3: <b>Advertisement not approved</b></td>
  </tr>
  <tr>
    <th>Why</th>
    <td><b>Practical goal:</b> Preview the flow in case of the advertiser not approving the created advertisement</td>
  </tr>
  <tr>
    <th>Where</th>
    <td><b>Environment:</b> User and advertiser's Web browsers connected to the internet</td>
  </tr>
  <tr>
    <th>Who</th>
    <td>
      <b>User:</b> An authenticated user<br>
      <b>Advertiser:</b> An authenticated advertiser
    </td>
  </tr>
  <tr>
    <th>When</th>
    <td>The advertiser created an offer, the user bid on it, the advertiser accepted, the user completed the task within the agreed time-frame but the advertiser did not approve the created advertisement</td>
  </tr>
  <tr>
    <th>How</th>
    <td>
      <b>Offer creation:</b> Advertiser creates an advertisement offer<br><br>
      <b>Offer acceptance:</b> Users bid on the given advertisement offer within the bidding time limit, and the advertiser accepts the user(s) which they consider capable of accomplishing the task<br><br>
      <b>Advertisement creation:</b> User completes the task before the offer deadline and uploads it to the platform for review<br><br>
      <b>Advertisement acceptance</b> Advertiser disapproves the created advertisement<br><br>
      <b>Advertisement not approved</b> Advertiser decides if the deadline has to be extended and asks the assigned user to make modifications, or if another user has to be assigned to the task
    </td>
  </tr>
</table>