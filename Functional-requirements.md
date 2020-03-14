<table>
  <tr>
    <th>Requirement</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Resource access</td>
    <td>Allow resources access for users from the following third-party social-media platforms: Facebook</td>
  </tr>
  <tr>
    <td>Registration for advertisers</td>
    <td>Implement registration for advertisers</td>
  </tr>
  <tr>
    <td>User groups</td>
    <td>Implement user group access, initially following groups: advertiser, user, administrator</td>
  </tr>
  <tr>
    <td>Offer creation</td>
    <td>Implement UI-based advertisements offer content creation. Should be available for advertisers only. The status of advertisement is set to <b>New</b></td>
  </tr>
  <tr>
    <td>Advertisement publishing</td>
    <td>Application should allow advertiser to publish previously created advertisement content on demand. After publishing advertisement offers can’t be modified. Advertisement should define an open for bidding time range. The advertiser can decide if the status of the new offer should be <b>Open</b> or <b>Closed</b></td>
  </tr>
  <tr>
    <td>Offer bidding</td>
    <td>Users should be able to bid on a specific advertisement. Bidding supposes filling of mandatory fields … and … optional fields. User bid is visible only to the advertisement offer owner</td>
  </tr>
  <tr>
    <td>Advertisement bid acceptance</td>
    <td>At any moment from the creation of the advertisement until the set end of time range Advertiser can accept one of the existing bids and close the advertisement bidding. When accepting a specific bid a message automatically is sent to the winner communicating that she is the chosen one. All other bidders receive a message with apologizes. The status of the advertisement is set to <b>Assigned</b>. The Advertise expiration date is set to current date + accepted timeline effort</td>
  </tr>
  <tr>
    <td>Expired Advertisement</td>
    <td>At the very moment an Advertisement with status <b>Assigned</b> passes over the expiration date, its status is set to expired, a notification is sent to both the advertiser and the user. The offer’s status is reverted to <b>open</b></td>
  </tr>
  <tr>
    <td>Ready for review Advertisement</td>
    <td>When User completes the assignment she is allowed to change the status into <b>Ready for review</b>. A notification is sent to the advertiser</td>
  </tr>
  <tr>
    <td>Review process</td>
    <td>At any time, the advertiser is allowed to review an assignment that has status <b>Ready for review.</b> When the advertiser starts reviewing, the status of the offer is set to <b>In review.</b></td>
  </tr>
  <tr>
    <td>Advertisement acceptance</td>
    <td>The status of the offer is changed to <b>Review accepted.</b> A notification is sent to the user, asking her to post the created content on social media platforms. The bank account of the user is increased by half the amount specified in the offer, while the advertiser’s bank account is decreased by the same value + taxes</td>
  </tr>
  <tr>
    <td>Advertisement decline</td>
    <td>If the advertiser disapproves the created content, he will decide if the offer timeline should be extended, or if another user has to take the task. The advertiser can set the status of the offer to either <b>Open</b> or <b>Assigned</b> to the same user.</td>
  </tr>
  <tr>
    <td>Post to approve</td>
    <td>After the user posted the created advertisement on social media platforms, she is allowed to change the status of the offer to <b>Awaiting approval</b> and offer a link to the posted content. A notification is sent to the advertiser</td>
  </tr>
  <tr>
    <td>Post approved</td>
    <td>When the advertiser approves the post, the second half of the amount specified in the offer is extracted from the advertiser’s bank account, and added to the user’s bank account. The status of the offer is set to <b>Closed</b>. The advertiser can set the status to <b>Open</b></td>
  </tr>
</table>