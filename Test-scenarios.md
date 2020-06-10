## Scenario 1
### Registration for advertisers. Advertiser enters valid credentials.
1. Advertisers goes to the registration page.
2. Advertiser chooses to register as advertiser.
3. Advertiser enters valid credentials.
4. The system checks if the credentials are valid.
5. The system creates a new user profile of type advertiser.
6. Advertiser is redirected to the login page.
## Scenario 2
### Registration for advertisers. Advertiser enters invalid credentials.
1. Advertisers goes to the registration page.
2. Advertiser chooses to register as advertiser.
3. Advertiser enters invalid credentials.
4. Advertiser cannot submit the form until the credentials are valid.
## Scenario 3
### Login. User enters valid credentials.
1. User goes to the login page.
2. User enters credentials.
3. The system checks if a profile with the given credentials exists.
4. The system returns a new token to the user.
## Scenario 4.
### Login. User enters invalid credentials.
1. User goes to the login page.
2. User enters credentials.
3. The system checks if a profile with the given credentials exists.
4. The user sees an error that the credentials are invalid.
## Scenario 5.
### Advertisement offer creation.
1. Advertiser goes to the New offer page.
2. Advertiser fills the form with the required data.
3. The system creates a new offer.
4. Offer appears in the Browse offers page.
## Scenario 6.
### Influencer bid creation.
1. Influencer goes to an open offer's page.
2. Influencer accesses the Bid tab.
3. Influencer fills the form.
4. The system creates a new bid.
5. Influencer cannot create any more bids for that offer.
## Scenario 7.
### Offer assignment.
1. Advertiser accesses the page of the created offer.
2. Advertiser accesses the Bids tab.
3. Advertiser chooses the bids to be accepted.
4. Accepted bids now have status ACCEPTED.
4. Influencers are now assigned to the offer.
5. Assigned influencers appear in the list of assigned influencers visible to the advertiser.
6. Offer status changes to ASSIGNED.
7. Offer is no longer displayed in the Browse offers page.