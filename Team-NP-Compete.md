## Members
* Marc Rossi - Team Leader 
* David Koleczek - Secretary
* [Jacob Calkins](mailto:jcalkins@umass.edu) - Integration Liaison (email me if you are an IL not on the slack channel)
* Matthew Gimlewicz - Customer Liaison 
* Haoc Chen
* Nicolas Dumont - Project Manager

Model 2 => login, CC processing activities, registration, photo upload, status posting, comment posting

## User Stories and Non-Functional Requirements 

### User Stories
_Who does what to whom with what and why?_
#### Account Creation:
Bob receives an invitation link.
Bob is redirected to an account creation web page in their web browser.
Bob provides real name, e-mail, address, billing information and CC info (based on Stripe API), birthday.
Bob accepts the 25-page terms of service.
Bob selects submit on the account creation form.
Bob checks his credit card statement to get the exact amount that was charged for verification.
Bob fills in the amount in a popup window in his browser.
Bob’s account is now created and he is redirected to his Members Only homepage.

#### Members Only Feed: 
Bob is able to scroll through other user’s posts that he is able to view
Bob is able to view his own posts in the main feed
Bob’s feed content will contains status updates, images, and comments
Bob is able to select images that appear in his feed and apply filters which are then posted
Bob is able to select an account settings button from the feed page

#### User Posting:
##### Commenting:
Bob is browsing the feed and sees a post (photo, status, or link) that he would like to comment on.
Bob selects the ‘Add a comment’ box.
Bob types in his comment which may consist of text, hashtags, or URLs.
Bob selects a submit button.
Bob’s comment is now visible on Members Only.

##### Photos:
Bob wants to post a new photo to his feed.
Bob selects a post photo button available from the top of the post box on his feed.
Bob is prompted to upload a photo from his computer, and is presented with a file browser.
Bob selects the photo he wants from his system’s file browser.
Bob selects the “next” button at the top right of the box where his photo is presented to him.
Bob is presented with filtering options for his photo before uploading to his feed.

##### Link:
Bob wants to post a link to his feed.
Bob selects the link button available from the top of the post box on his feed.
Bob types / pastes the link into the popup box.
Bob selects the submit button and the link is shortened and uploaded into the post box for any additional text to be posted with it.

##### Status:
Bob wants to post a status to his feed.
Bob types a status into the “Post” box.
Bob select the submit button and the post is uploaded to the Members Only feed.

#### Inviting New Users:
Bob has accumulated enough points (100 points needed) to enable his invitation functionality.
Bob wants to invite an outside friend to Members Only. His name is Bib.
Bob goes to his account screen and selects the newly activated “invite new member” button.
If Bob is an idol, then he is not constrained by this points limitation and the “invite new member” button is always available. 
Bob is prompted for an email address.
Bob inserts Bib’s email address into the dialogue box and selects the submit button.
Members Only sends an email to Bib’s address with a link to the login page.

Bib repeats the account creation user story, as long as he does so within 4 days of getting his invitation.
If Bib waits until after the 4th day, the link expires and Bib is no longer allowed to create an account using this link. Bob also loses 100 points in this scenario. 

#### Account Settings:
Bob selects an account settings button available to him above his feed.
Bob is redirected to his Members Only account settings page.

Bob is able to select the update credit card button
Bob is able to type in his new credit card information
Bob is able to select the submit button that will update his credit card information
Bob is submit new charge amount to pop up

Bob is able to select the change email button
Bob is able to change his email
Bob is able to select the submit button for changing his email address

Bob is able to change his account privacy by selecting an account visibility toggle
Bob can have his account privacy set to “visible to everyone”
Bob can have his account privacy set to “only visible to invitees”

Bob is finished with changing his account settings and selects a Members Only button to go back to the main feed. 

#### Reward/Punishment System: 
Bob is able to receive points for participating on Members Only.
##### Bob receives points as follows: 
* Bob gains +100 A successful invitation 
* Bob gains +25 Share photos
* Bob gains +10 Comment on posts
##### Bob loses points as follows (points cannot be less than 0): 
* Bob loses -100 on unsuccessful invitation
* Bob’s points are reset to 0 if content is flagged and removed


#### Image Filtering:
Bob wants to filter a photo he posted on his feed.
Bob selects the photo in the feed and selects the “filter photo button”.
Bob views the filters in the editor view by selecting on the one he wishes to apply.
Bob applies his photo filter by selecting “apply filter” button.
Bob’s filtered photo is now visible on Members Only.

Admin wants to filter one of Bob’s photos.
Admin selects the “filter photo button” on Bob’s photo.
Admin views the filters in the editor view by selecting on the one he wishes to apply.
Admin applies his photo filter by selecting “apply filter” button.
Admin filtered photo is now visible on Members Only, but shows up as the original photo to Bob.

Admin wishes to add sponsored content to one of Bob’s photos.
Admin selects the “filter photo button” on Bob’s photo.
Admin can apply sponsored content by selecting “add sponsored content”.
Admin browses the available content that can be added in the sponsored content view.
Admin selects the sponsored content he wishes to add and can position it in the editor view.
Admin applies his photo filter (with the sponsored content added) by selecting “apply filter” button.
Admin filtered photo is now visible on Members Only, but shows up as the original photo to Bob.

Bob/Admin wants to remove the filter on the photo of Bob.
Bob/Admin selects the photo and selects the “filter photo button”.
Bob/Admin selects the “remove filter” button in the editor view.
The photo is now in its original state. (Of course, Bob cannot remove the Admin’s filter because he doesn’t even know it’s there)

#### Owner Functionality: 
Bab, the Owner, wants to invite Bub (a B-list celebrity) to Members Only.
Bab navigates to their account settings page to the “invite new member” button.
Bab adds Bub’s email address to the dialogue box that pops up and selects submit.
Members Only sends a link to the login page to Bub’s email.
Since Bub is an “idol”, they can use the link to login whenever they want.

Bab wants to remove some content that violates the terms of service.
Bab navigates to the content and selects the “delete data” button.

Bab wants to make Beb an admin on Members Only.
Bab navigates to Beb’s profile page and selects the “make admin” button.
Members Only now upgrades Beb’s user privileges to “admin” status.

#### Outside World Functionality:
Sally, who is not a member of Members only, cannot view the main feed.
Sally can view the generic login/home page

#### Logging in/out: 
Bob wants to login to Members Only to see his home page.
Bob navigates to the Members Only login page in his web browser.
Bob correctly enters his password in the password box.
Bob enters his email address in the email address box.
Bob selects "Login".
Bob's email address and password are validated, Bob's browser loads Bob's Members Only homepage.

Bob wishes to logout of Members Only.
Bob navigates to the “Logout” button by clicking on the settings/account button.
Bob selects “logout”.
Bob’s browser is redirected to the Members Only login form.












### Non-Functional Requirements
#### Database:
We will need a PostgreSQL(https://www.postgresql.org/) relational database running on a Windows or Linux server. 
It is released under the PostgreSQL license which is similar to the BSD or MIT licenses. It is completely free and open-source to use for any purpose, but no warranty or support will be provided.

PostgreSQL is more than sufficient for the needs of Members Only. It will easily be able to handle the amount of data we will be storing and accessing and supports a very standard implementation of SQL. Additionally, it is widely used so finding documentation and help should not be a challenge. There are packages for interfacing with PostgreSQL for many programming languages that other parts of the application may use including but not limited to Java, Python, and JavaScript (through node.js).

The goal of the Postgres database will be to store the data and retrieve it as per our functional requirements (user stories). Examples of what will need to be stored in the database includes, but is not limited to: 
User identification information (password, name, address) 
Members Only Content (image links, comments)
User usage data (IP address, time spent hovering over graphic elements)

#### Web Server:
We believe the best service to use for web server is Node.js. This is because we foresee Javascript acting as the main link between our web pages and the database populating them. Javascript is an extremely powerful language in the world of website development, which ultimately is what Members Only is. JavaScript will be able to act as the bridge between our web pages and our database. As a result our research has shown that Node.js is the best service when planning to integrate large amounts of Javascript. Node.js also has the benefit of being quick, has a large user base for debugging as it is an open-source platform, and importantly open-source means free. As a result, this is why we have selected Node.js for our web server.

#### Credit Card Processing:
We will use Stripe credit card processing software to handle all credit card charging and validation requirements. Stripe can work alongside PostgreSQL by providing support for storing, updating, and validating user credit card information. The API is supported in Curl, Ruby, Python, PHP, Java, Node.js, Go, .NET which can easily coordinate with our back-end implementation. Stripe provides documentation which includes examples for nearly all credit card charging/storage use cases, and has an extremely well written instruction suit on how to develop tests utilizing the software. Its API is one of the most capable and informative in its class. The API can be found here https://stripe.com/docs/api. 

Stripe also supports subscription payments, making our quarterly credit card charges integrate smoothly into the software. We need to lock down credit card information, so relying on open-source software would be a red flag. Stripe’s rate is 2.9% + 30¢ per successful charge.

Stripe has a flexible bulk micropayment option, you can negotiate a deal with them directly and you can also defer payments to avoid the number of times you have to pay the fee: https://support.stripe.com/questions/batch-multiple-transactions-from-one-customer-into-a-single-charge

#### Environment, Performance, and Privacy: 
For our usage, the technologies outlined above work well in conjunction. For example, we would be using Node JS for our Web Server, which integrates nicely with our database, our credit card processing, and is built using Javascript which simplifies our development quite a bit.

When talking performance, we can outline a few acceptable outcomes and provide limits on what becomes unacceptable. For most users, page load times should take no longer than 3 seconds on an average consumer machine with a consumer grade wifi connection. Any longer, on any page, at any time (unless they have a subpar machine running on wind power that is 400 million miles from the sun), and our users will become frustrated.

We should be able to perform all of our tasks every time a user wishes to do something inside this 3 second guideline, and we should also be able to test using this value for realism and repeatability. If our machine would run faster than we’d expect a consumer machine to run, then we tweak the value to be under 3 seconds. If the opposite, we’d increase the time. During this process, we communicate with the customer about our performance goals, and outline what is realistic given the task at hand, and demonstrate how our testable values would change in real-world scenarios. This provides the customer with a clear outline of what to expect and what not to expect (ie. instant load times).

Lastly, we want to keep our customers safe and our members private (to threats, not necessarily to our customer). This means complying with regulations as necessary, and unlike Facebook actually complying with the letter of the law. For example, if we operate in the EU we must comply with the “right to be forgotten”, which means if a user wishes to delete their account and their data we must comply lest be burdened with an astronomical fine. In the US, these laws are more fuzzy and we can operate slightly differently. That said, we must ensure that personal data such as credit card info, email addresses, and the like are all locked down and never leaked from our database or our integrations with Stripe.

When it comes to safety, we also need to address the question of whether someone should be allowed to prevent someone from watching them. This is a customer decision, and more of a moral dilemma, so we will put that up to their discretion.
