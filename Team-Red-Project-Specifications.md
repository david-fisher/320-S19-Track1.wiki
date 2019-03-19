Introduction
============

Members Only is an exclusive online community meant for civilized adults in the modern world. Membership is by invitation only and all identities are verified before access to the site is allowed. Members can post, share photos, and comment on others' posts and photos to gain points, which can be redeemed for invitations, where they can send out a link to a friend or family member to invite to the site.

Project Objectives
==================

-   Make an invite-only website where members can make text and image posts, and comment on the posts of other users they follow.

-   Give five key celebrities special accounts able to invite as many people as they want, with the goal being they each invite one thousand people to start.

-   Require identity verification for members to make accounts by making small charges on their credit card every three months.

-   Allow members to earn points by participating on the site and allow them to invite members once a point threshold has been reached, with the goal being one hundred thousand members by the end of year one.

-   Collect member data for sale to third-party buyers and maintain a high quality of data collection.

Site User Roles
===============

Members Only will have five roles for users:

-   Members

-   Idols

-   Moderators

-   Admins

-   Owner

Functional Requirements for User Roles
======================================

Members
-------

1.  Membership by invitation only

2.  Members can login/logout of their account

3.  Information Requirements: name, birthdate, phone number, address, credit card information.

1.  Failure to verify your account information results in membership termination, and our data on them to be thrown out.

2.  Credit card is initially charged to verify user. Periodic charges occur monthly. All charges are $0.20 - $0.45.

1.  Failure to pay results in membership termination, and if they also fail to verify our data on them is thrown out.

4.  Members can update their information later and have it reverified

5.  Members can make text posts and image posts, and comment on the posts of those they follow.

1.  Image posts can have a caption.

2.  Members can add filters to their images and later remove them

1.  Filters will insert idols and sponsored items into applied images

4.  Comments can include text and urls

1.  In the resulting post, all urls are replaced with shortened urls in the format of "membersonly.xxx/l/12345" redirecting to the replaced website

7.  Members can modify their visibility to other members.

1.  Possible visibility states are:

1.  Public

2.  Only those following me (and people I invited)

3.  Private

3.  Members names will always be public.

4.  This does not apply to members who joined through said user's invite link. Invited users can permanently see everything from invitees.

5.  Initial State is a member is visible to everyone.

9.  Members can modify who's posts they see on their feed.

1.  Possible states are:

1.  Everyone

2.  Only people they follow

3.  Only their own posts

11. Members have points that they can gain/lose.

1.  Add 10 points gained for posting photos.

2.  Add 5 points gained for a status update.

3.  Add 20 points gained for leaving a comment.

4.  Subtract 1000 points to make a Members Only invite link.

1.  4 day timeout until invite expires

2.  Invite also expires after being redeemed

3.  A member can have only one active invite link at a time.

4.  Add 50 points for someone using your invite link.

5.  Subtract 100 points an unsuccessful invitation.

13. Members have a profile page.

1.  Profile pages contain.

1.  The user's name.

2.  Information about the user.

3.  The number of points of the user.

15. Members can follow other members.

1.  Posts made by followed members go to the member's feed.

17. Members cannot remove their posts.

Idols
-----

1.  Can do everything [Members](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#bookmark=id.rboofqjreunj) can do

2.  Idols have infinite invite links

3.  Idols can have multiple active links at a time

Moderator
---------

1.  Moderators have a feed of posts flagged by the system

1.  Moderators can remove flags on posts

1.  This removes the post from the Moderator feed

3.  Moderators can also toggle the visibility of a post

4.  Moderators can send a post to owners for deletion

Admins
------

1.  Admins have a feed full of the most popular posts of the day

1.  Admins can place hidden hashtags on member's posts and comments

1.  Admins are able to remove hashtags from posts and comments

3.  Admins can apply filters to pictures without a member's permission

1.  These filters are not visible to that member and can't be removed by that member

Owner
-----

1.  Owners can delete accounts and posts

1.  This does not delete the data we have on that member unless specified to do so

3.  Owners have a feed with all posts and comments recommended for deletion by admins

1.  Owners can delete posts

2.  Owners can restore posts

1.  If posts are invisible when restored they're made public again

2.  Restored posts removed from Owner feed

5.  Can create Moderators and Admin accounts

6.  Can create Idol accounts

System Components
=================

Members Only requires the following components to function:

-   Web Client

-   Web Server

-   Database

-   Credit Card Processing Service

-   Anti-Child Porn (Anti-CP) filter

Non-Functional Requirements for System Components
=================================================

Web Server
----------

1.  Store all website component files for Members Only

2.  Takes in Members Only content requests and sends the necessary files back

1.  Queries the database for individualized content when needed

4.  Follows RESTful API

Web Client
----------

1.  Our web client is responsible for rendering our web pages on the user's local machine through the web browser.

2.  Write programs for the web client that provide the implementation for our website design.

1.  Consists of individual UI components, usually styled, that are packaged together for the user to see all at once.

2.  On the web client we can add scripts to automate editing of these individual UI elements (along with their styling), that can be based on user interactions.

4.  At a very high level, it sends and receives information to and from our web server to create a unique and interactive experience for our users.

5.  The idea of this is to be able to run on most web browsers.

6.  Satisfies RESTful API

Database
--------

1.  Database will store a Member's Only user's information information, such as:

1.  All the information entered when a member registers their account

1.  This is specified above under "Member"

3.  Their site user role

4.  Their privacy settings

5.  Their number of points

6.  Who they are following

7.  Who invited them

8.  Their posts

1.  When their posts are uploaded

3.  Databases will store information about each post, such as:

1.  In the case of a picture

1.  Time spent hovering over the post

2.  What filters were applied and if they're visible to the original poster

3.  Image caption

3.  The comments on the post

1.  Member's Only commenter account

2.  Hidden hashtags applied to a comment

Credit Card Processing Service
------------------------------

1.  Verify that provided credit card information is linked to an existing credit card

2.  Verify the credit card information matches the member's supplied information

3.  Charge provided credit cards $0.20 - $0.45

1.  This is done upon user registration to verify the user.

2.  After registration, charges will occur monthly.

System Component Details
========================

Web Server
----------

-   Apache Tomcat:

-   Layout:

-   Deploys Java Servlets.

-   Supports up through Java 8, which is what we will be using.

-   Using:

-   WebSocket API allows for seamless integration of Members Only given our usage of Java and JavaScript.

-   Communication:

-   The web server will receive content requests from the website and process them. In doing so, it may make repeated requests to the database API and compile a content package. This package will then be sent to the client page in one go. This allows us to minimise processing on the client end and allows our site to load and run faster on older/weaker machines.

Database
--------

-   MySQL: Based on the client server model (client requests a service from the server, server performs the service, the connection terminates). Supports data being accessed/stored across storage engines (storage engines). Master-slave configurations that allow failover. Stores data in tables and rows.

-   Communication:

-   The mySQL database will have a wrapper API written on top of it which allows for easier calls from the web server to the database, and also allows us to change databases in the future without needing to change the web server. When the web server makes a request for specific data, the database API will parse that request into database commands, retrieve the data, and send it back to the web server. These commands will be small, requesting specific info. The communication between the web server and the database must be efficient, as the web server will make frequent calls to the database.

Web Client
----------

-   Vue.js: A progressive front-end framework. Vue.js is by a large margin a better front-end framework than all of the other options available. It's approachable, meaning it is easy learn and pick up (especially when compared to other frameworks). It's versatile, meaning it integrates well with other libraries and can be used as a library for specific web pages, or a framework for all our web pages. It's performant: it is similarly fast or faster than other frameworks, scales just as well or better, and is very optimized for memory. Vue has interesting and useful features such as the single-page feature, which smoothly and asynchronously can route users to different pages.

-   For our frontend design implementation, we will be using HTML/CSS and Javascript. At a high level, HTML programs allow us to specify the specific UI elements we want in our page, while CSS allows us to style and position these elements. Javascript allows us to automate the editing of the HTML/CSS, possibly based on user interactions. This stack is the standard for web developers everywhere, and these are the languages browsers can understand. Not only does this stack integrate with Vue.ls, but it will also give us a wide range of component libraries and base source code that will allow our pages to be developed faster and make our pages look a lot prettier.

Credit Card Processing Service
------------------------------

-   Stripe is a credit card processor that many websites use. We can securely make credit card transactions by using Stripe JS. Stripe charges a flat rate of 2.9% + 30¢ but this can be negotiated for a different rate as to not risk a deficit. Integrating Stripe is also quick and easy with clear documentation as well as examples. Stripe has data portability, meaning they will provide assistance for transferring CC information to another processing service if we change our mind. It also has many features that other payment processing softwares have such as charging credit cards like Visa and American Express as well as pre authorizing credit charges. Lastly, it's not PayPal.

Anti CP Filter
--------------

-   PhotoDNA: <https://en.wikipedia.org/wiki/PhotoDNA>

-   PhotoDNA is a technology developed by Microsoft that identifies similar images to known images. It computes a hashed "fingerprint" for an image that remains constant even when changes are applied to the image. It can be used to identify known CP and remove it. The technology is free and handles any CP without our intervention and without the images ever being stored on our database.

System Component Integration
============================

How System Components Will Communicate

Communication between the web client and web server should be minimised as much as possible. This is because there will be up to millions of clients connected at one time, and bandwidth is expensive. In addition, fewer server calls is better for users with slow internet and easier for their browser to handle. Our implementation will make a single call to the server for things such as loading more content. The web server will take that call and make a series of calls to the database API to gather the data required to generate the posts. Once generated, the web server will send the batch of posts back to the client as a single message, which completes the call. Any processing of images and creation of post data will come from the web server, which allows our service to run better on slower computers, and makes our system much less exploitable. Anything which is done on the client can be changed by a malicious intruder, so by doing all processing server side we ensure it is done correctly.

On the other hand, communication between the database and web server will likely be frequent. This is because the database API should be designed so that it takes simple calls to get basic data, and the data processing should be done on the web server. This way the database isn't trying to do anything more than retrieve data, which is important where speed is involved. This also allows us to upgrade our speed simply by expanding the web server, rather than having to create some sort of pseudo-processing center for the database.

Design Specifications
=====================

The Look and Feel of Things

For this project, we are largely going for a darker more vision-friendly theme. Slightly red tinted, the color palette for the website would largely follow that of this document. Boxes should have rounded corners and movements should feel smooth and flowy. Colors should not be harsh or stand out in such a way as to take away from the user experience.

Logic Diagrams
==============

![](https://docs.google.com/drawings/u/1/d/sgWQK1xmJ_UhOIsAzdhZuUw/image?w=624&h=376&rev=662&ac=1&parent=1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI)

Success Criteria
================

Success will be measured by quarterly counts of membership numbers and data collected. The goal is to achieve one hundred thousand members by year one and have an annual increase of ten thousand users. Data collected should be the number of users multiplied by ten for any given month.

Site Map
========

![](https://docs.google.com/drawings/u/1/d/sOEa2qU6hX1MqOEFl0mvncA/image?w=624&h=521&rev=64&ac=1&parent=1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI)

Content Plan
============

The content will come from members, who will make both text posts and image posts as well as celebrities who will do the same. The content will be moderated by the site moderators, who will patrol the site with the assistance of a basic algorithm which will flag posts for moderator reviewal. In addition, content can be modified by site admins who can add hashtags to posts to assist with user searches.

Marketing Plan
==============

Five celebrities will be selected and made idols on Members Only. They will send out invite links to their fan base so that their fans can become followers of them on Members Only. In addition, we will run ads on other social media sites targeting the differences in our platforms.

Site Maintenance
================

Primary maintenance comes from the System's photo filter and the moderators, who will review the any posts flagged by the system and refer illegal posts to Owners for deletion. The System may flag posts it deems potentially troublesome and Admins may decide to make them invisible and/or report them to an Owner. Owners will create new Moderators and Admins to help maintain the website as it grows. Owners will also create new Idol accounts for celebrities that want to join Members Only, as well as remove any data from the database, as no other role will have access to the database.

Project Timeline
================

### Presentations:

-   Requirements presentation due Tuesday, March 5.

-   High Level Design Presentations due Thursday, March 28.

-   Low Level Design presentations due Thursday, April 25.

-   Demo or Die on Friday, May 3.

### Meetings:

-   02/28/2019

-   03/07/2019

-   03/21/2019

-   03/28/2019

-   04/04/2019

-   04/18/2019

-   04/25/2019

-   05/01/2019

Budget
======

We have no formal budget and instead rely on slave student labor for production. Any third party software used must similarly be free. The authors of this document do feel a pizza party should be in order upon successful completion of a product, however. Said pizza party currently has a budget of two USD.

Profit
======

Members only is built on the idea of micro charging its user base. Each member will be charged on a monthly basis, with charges in the range of $0.20 to $0.45. Meaning, if we meet our success criteria of 100k members at the one year mark, that means we will be making on average $390,000 a year. Also, sponsors who want their merchandise to be filter options on Members Only will pay money for us to do so. In addition to this, the data we store on webpages and members can be sold to make a profit. Since out user information is curated and 100% accurate as a result, our Members information will be highly profitable. Lastly, there will be places for advertising on Members Only in the case that we decide to sell out.

User Story Index
================

-   [Admin adds sponsored content (2)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.o88uhqlzvmrd)

-   [Admin filters Photo (2)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.o88uhqlzvmrd)

-   [Moderator Refers a Post For Deletion (15)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.qi3ty8vb05ww)

-   Moderator[ removes member (7)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.5rbry457a4t2)

-   [Anyone views Welcome page (9)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.dq0q54x181go)

-   [Idol invites new member (19)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.q9oy684d3nxy)

-   [Idol posts comment on photo/link/status (26)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.9482s0vxer69)

-   [Member accepts TOS (1)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.z070hfinegdx)

-   [Member follows member (3)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.j1dntn19718k)

-   [Member inserts sponsored item into photo (16)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.lmipopxmuin8)

-   [Member invites new member (3)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.j1dntn19718k)

-   [Member loses points (3)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.j1dntn19718k)

-   [Member posts comment on photo/link/status (5)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.8oerm2erbl4s)

-   [Member posts link (12)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.6txbqd9s2bke)

-   [Member posts photo (2)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.o88uhqlzvmrd)

-   [Member posts status (12)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.6txbqd9s2bke)

-   [Member receives points for posting photo (2)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.o88uhqlzvmrd)

-   [Member receives points for comment (5)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.8oerm2erbl4s)

-   [Member receives points for text (25)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.xgyoeiilibui)

-   [Member requests credential recovery (14)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.d6sxi957lg08)

-   [Member reverses a filter they applied to a photo (CANNOT reverse admin applied filters, cuz they can't see them). (13)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.ge6m7hrrzz97)

-   [Member signs in (5)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.8oerm2erbl4s)

-   [Member signs out (10)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.z1nc55aaajvm)

-   [Member toggles account visibility (8)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.e49a4vxsxp5)

-   [Member unfollows member (30)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.tw969dl1mj1k)

-   [Member updates profile (27)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.5cavvcqxer8w)

-   [Member verifies cc charge amount (17)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.vdbybh3tb3at)

-   [Member views feed (5)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.8oerm2erbl4s)

-   [Member views other members? Profiles (11)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.rc1pf84tiaqk)

-   [New Member receives invite link via other Social Media (6)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.vft06ydyvbpi)

-   [New member accepts invitation (1)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.z070hfinegdx)

-   [New member rejects invitation (by ignoring for four days) (3)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.j1dntn19718k)

-   [Owner Buys idols (19)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.q9oy684d3nxy)

-   [Owner deletes data (20)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.ycvn5nx318c3)

-   [System charges cc selected amt (1)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.z070hfinegdx)

-   [System confirms CC# (1)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.z070hfinegdx)

-   [System creates admin (21)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.haou9bje3ffr)

-   [System flags bad photo (22)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.fymi4sdhm3s8)

-   [System records IP and time spent hovering over graphics (23)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.9fkaathju2au)

-   [System sends usage to database (23)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.9fkaathju2au)

-   [System shortens URL (24)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.oiwmhklcwl2h)

-   [Member adds a filter to their photo (29)](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.b23vekmxcyu1)

#### User Story 1:

##### Member Registers a New Account

Dominic receives an invitation link in his email to become a member of Members Only. He selects the link and is brought to the information requisition and verification page. Dominic enters his first name in the box with the text "First" under the label "Name" and his last name in the box with the text "Last" under the label "Name". Under the label "Address", he then enters his address into the box with the text "Address Line 1", his apartment number into the box with the text "Address Line 2", his hometown into the box with the text "City", his state into the box with the text "state", and his zip code into the box with the text "Zip Code". Under the label "Phone" he enters his  phone number into the box with the text "Phone Number", then his email into the box with the text "Email" under the "Email" label. Next he enters his credit card number, expiration in MM/YY format, and CVV in the boxes with the appropriate texts under the "Credit Card" label. He selects "generate charge", which causes the system to charge his card a random amount between 20 and 45 cents. Dom Checks his bank account and sees the charge, then enters it on the website before selecting the check box next to "I agree to the Terms and Conditions" without ever selecting on the text and reading through them of course. Dom's information is then verified as correct, prompting Dom to be brought to the Account Creation page. Dom then fills in his desired password of 8 or more characters into the box labeled "Password" and enters the same thing into the box labeled "Confirm Password". Upon selecting "Submit", Dom's new Member Only account is created and he is brought to his Feed.

#### User Story 2:

##### Admins Applies a Filter to a Member's Picture

Tony Stark has an account and is a verified member. He decides to post a photo of his new suit. He selects "Post an Image" from his Feed, selects the photo from his computer, and selects "Post". The photo is posted and his account is credited with 10 points. Two weeks later, a Members Only admin decides his photo deserves a box of BHER hot-rod red paint in the background, and edits it in. Tony is not notified and when looking at his photo does not see the altered version. He only finds out weeks later when his wife, Peper, shows him his profile page from her phone. He cannot remove it. He posts the unaltered image again and tries to delete the old one. He cannot, and the unaltered image is later changed as well by a different admin.

#### User Story 3:

##### Member Creates Invite Links to Invite a New Member

Jacob Bisset, after accumulating 1450 points on Members Only, decides to generate invite links for his mom and dad. Jacob can only have 1 active invite link at a time, so he first invites his mom. He does this by selecting "My Profile" from the feed, which takes him to his feed. He then selects "My account" and is taken to his user profile. He selects "settings" and is taken to his settings page, where he selects "generate invite link". The system checks his points to ensure they are over 1000 and that he has no active invites, and then generates a custom URL he can email to his mom. His mom opens the link sent to her in an email saying "Open this link to sign up". She is taken to the Information Requisition and Verification page where she fills out the form as detailed in User Story 1. With accurate information and a valid credit card number, she is verified and taken to the Account Creation page. She types in a password with eight or more characters into the box labeled "Password". She tries to type the exact same thing into the box labeled "Confirm password". She selects "submit", and the system compares the two inputs and, having confirmed they are not the same, creates a red box detailing as such and requesting that she try again. Once she fixes the issue, she selects submit once more and is taken to her feed, at which point  Jacob gains 50 points for a successful invitation and is allowed to create another invite link. Jacob then creates an invite link and emails it to his father. His father on the other hand ignored the email; 4 days later JB received a penalty of -100 points for an unsuccessful invitation.

#### User Story 4:

##### Members See All Posts Made by Invited Members

Donald Trump decides to move from twitter to Members Only. He is given an invite link by one of his supporters, and creates an account as detailed in User Story 3. The supporter gains 50 points, and Trump is able to set up his account. He enters his credit card as verification, and after validating his info, he is able to post his first message about whatever he's thinking about that day. His supporter however has decided that they will vote anybody except Trump though, and posts as such. Trump is always able to see these posts by default, and is sad.

#### User Story 5:

##### A Member Logs In to Comment on a Member's Post

A member goes to the Welcome page of Members Only. He selects "log in" and is presented a sign-in view with email and password fields. He enters his email in the box labeled "Email" and his password in the box labeled "Password" and hits enter. He is then brought to his feed where posts visible to him are displayed in chronological order with newest posts being displayed on top. This view is scrollable and in the center of the page. He scrolls down through the feed until he finds an image of his friend at his college graduation. He selects the comment button on the top right side of the post and enters: "congratulations" into the text field displayed then presses enter. The comment is posted and his account is credited with 20 points.

#### User Story 6:

##### A Member Earns Points for Making Posts, Comments, and Inviting New Members

Mia Khalifa posts 100 new pictures for her fans to see on her page. She receives 1000 points at 10 points per photo and redeems invitation link which she raffles off on her premium snapchat to a lucky fan. The fan does not claim the invitation link within the 4 days and she is penalized 100 points, bringing her down to 900 points. She selects the comment icon to bring up the comment text box and comments on fan pictures 50 times, generating 1000 more points at 20 points per comment.

#### User Story 7:

##### Owner Deletes a Post

The system flags one of Steve's photos, and an moderator investigates it. The moderator sees that it is an illicit image and makes both it and Steve's account invisible to everyone. The moderator notifies an Owner, who removes the content (but not Steve's data) from the database.

#### User Story 8:

##### Member Toggles Account Visibility

John Doe decides that he wants to hide from the deep state by toggling the visibility of his account on Members Only so that only people who follow John can see what he posts. John does this by going to his profile and selecting "Settings" then "Who can see my posts". He changing the setting from "Everyone" to "Only My Followers" and scrolls down to the bottom of the page before selecting the "Submit" button to save his selection.

#### User Story 9:

##### Non-Member goes to Members Only to View the Welcome Page

John Smith, after endlessly hearing about a new website called Members Only, decides he wants to visit the website and see what it's all about. John visits Members Only and is shown the Welcome page of the website. If he tries to access any other pages, he is redirected to the Welcome page.

#### User Story 10:

##### Member Logs out of Account

A member has been browsing Members Only all day and decides that she wants to log out of her Members Only account. The member, who is currently scrolling through Taylor Swift's profile, selects the "My Feed" button in the top right corner of the page, then the "Log Out" button on her Feed. She is logged out and sent to the Welcome page.

#### User Story 11:

##### Member Views another Member's Profile

George is scrolling through his feed. He wants to see other recent posts made by a user that he came across in his feed as well as features about their profile. He selects the member's profile picture and George's browser loads the member's user profile page. On the member's user profile page, the member's most recent posts are displayed as a scrollable view much like the Feed and the member's slogan is displayed under their name.

#### User Story 12:

##### Member Posts a URL that gets Shortened

Alex selects the "Post Some Text" button in the top right corner of his user feed page. A box loads, which he can use to type in what he wants. He types in a request for some information about a topic and presses the enter key (just a little faster than selecting the "Post" button) to post the status. The post is created and anyone who follows him (or whom he invites) can see his query. A member who follows him selects the comment icon and pastes a link to a website containing more information about the topic into the box which appears and selects submit. The resultant post features a shortened url generated by the system in place of the original website link. The shortened url redirects to the original website posted.

#### User Story 13:

##### Member Uses the Photo Editor

A member applies a filter to a photo that she had posted.  She later decides to reverse the filter. She does this by selecting the photo on her profile, which brings up the editor. She unchecks the filter from the list on the right, and selects "Submit". An admin then later applies a different filter to the photo but the member can't see the admin's changes, nor could they do anything about it.

#### User Story 14:

##### Member Forgets Their Password and Resets It

Sam forgets his password to his members account and wants to reset it. He navigates to the Members Only login page in his web browser and selects "forgot password" located beneath "login." His browser loads the credential recovery page with an email address box centered in the page. He correctly enters his email into it and selects "submit." His email address is validated and a 6 digit code is sent to his email. The password reset page contains a box with the text "Enter Code Here" with instructions telling Sam to check his email and enter the code there. He gets the code, enters it in the box and selects "Submit." His browser then shows a new password box and a confirm new password box. Sam enters his new password in both boxes and selects "submit." His account information is then updated, overwriting his old password with his new password. Sam can now login with his new password

#### User Story 15:

##### Moderator Refers a Post for Deletion

A moderator signs into Members Only using their account credentials. The moderator is brought to the Moderator Feed where they can view all posts flagged by the system. The moderator scrolls through the feed and dismisses posts which do not violate the TOS by selecting the "Dismiss" button. Dismissed posts leave the Moderator Feed. While scrolling, they see a photo that violates the Members Only TOS. They select the "Toggle Visibility" button under the post to make the post invisible to members. Then, the moderator selects the "Refer For Deletion" button beneath the post, and the system adds that post to the Owner feed.

#### User Story 16:

##### Member Inserts a Sponsored Item into Their Photo with a Filter

George wants to insert a sponsored item into a photo that he posted. He selects the photo from his profile, which brings up the editor. The image he is editing is in the center of the view, and a scrollable list of filters, both default and sponsored, are on the right. He scrolls until he finds a sprite of a Mr. Clean sponge and drags it onto his image. The item is overlaid onto the original photo as a draggable item. He drags it to where he wants it to be and selects "save changes." The photo is updated and reposted. The editing window disappears and he is presented with his profile again.

#### User Story 17:

##### System Deletes Member's Account after Credit Card Verification Failure

Brad is a member on the site who has previously completed the initial account creation for Members Only. Brad has a change of credit cards right before the periodic charge scheduled in the month of February. The system attempts to charge the card stored in the database and is declined. The failure to pay this charge results in membership termination of the account.

#### User Story 18:

##### Member Loses Points from Expired Invite Link

Brad finds Jacob really annoying. Jacob constantly sends Brad SMS's and he barely ever responds. Jacob went to a Taylor Swift concert one day and caught a piece of confetti with a Members Only invite link printed on it, placed there by the event staff. He registers as detailed in user story 1 and creates an invite link as specified in user story 3. He uses the invite like to invite his best friend Brad by SMSing him the invite link. Brad doesn't really like Jacob and so he ignores the invite without checking it. After four days the system takes 100 points away from Jacob's Members Only account.

#### User Story 19:

##### Owner Creates Idol Accounts

A Members Only Owner wants to get users for his app to make some money. As a marketing opportunity, the Owner partners up with Taylor Swift to create an Idol account for her so she can help advertise Members Only. To do this, the Owner logs into the Members Only Owner Feed and selects the "Create Idol" button on the side. After doing so, the Owner fills in the Idol's login credentials and personal information specified in user story 1 (excluding CC information) selects the "submit" button. The Owner then gives Taylor Swift her login credentials, and in turn Taylor Swift logs in and creates 10000 Members Only invite links to give to her fans at her next concert. Out of those 10000 members, many of them start posting and inviting themselves and the platform usage increases. Many users fail to register but due to the fact that idols do not have points associated to their account, Taylor Swift does not receive a point penalty.

#### User Story 20:

##### Owner Deletes a Flagged Post

The system flags a picture in a post as child porn and a moderator reviews the picture. The moderator realizes that the picture is child porn, makes the post invisible, and signals the Owner by selecting the "refer for deletion" button. The Owner then logs in with credentials and is brought to the Owner feed; which is full of posts referred to for deletion. The Owner views the flagged content, determines it is unfit for Members Only, and exercises his Owner privileges by selecting the delete button at the top right, which in turn deletes the post from the database. In addition, the Owner is prompted with the option to delete the Member that posted the content from the database. The owner selects "Yes," and the Member that posted the now deleted post has their account terminated and deleted from the database. The Owner then sees another photo that has been flagged for deletion. The Owner determines the picture doesn't violate Members Only policy so they select the "restore post" button. The post, if it was made invisible, it then made public again. The post is then removed from the Owner's feed.

#### User Story 21:

##### Owner Creates Admin/Moderator Credentials

The CEO decides to hire an admin/moderator to perform their respective administration tasks to help maintain Members Only. As an Owner, they log into Members Only with their credentials and are brought to the Owner feed. They then select the add admin or moderator button on the right side of the screen, and then the Owner specifies what administrative role they want to create. Following which, the Owner enters the desired admin/moderator's email in the box with the text "Email" and their desired password into both the box with the text "Password" and the box with the text "Confirm Password". They then select the only "Submit" button on the page. The system processes the request and creates an admin/moderator account with those credentials.

#### User Story 22:

##### System Flags Illegal Photos

A member has recently gotten into some illegal hobbies. In an attempt to spread her hobby, she uploads a photo of child pornography to Members Only. The system flags the photo as child pornography. The flagged post is then sent to the Moderator feed for review. A moderator is scrolling through their feed when the photo shows up. The moderator confirms that it is illicit material and they select the "Toggle Visibility" button under the post to make the post invisible to members. Then, the moderator selects the "Refer For Deletion" button beneath the post. An Owner sees the post on their feed with the image removed and the "Refer For Deletion" flag and removes both the photo and the user from the database. In addition, they flag the user's credit card as banned, preventing them from signing up again.

#### User Story 23:

##### System Stores Member Activity

Jack is a new user on Members Only. He just signed in. As the user was signing in, the client recorded the ip address of the user. The client sends a request to the backend to the server to store this data. The user then scrolls through the first post on his feed. He sees a picture and hovers over it with a mouse. The client records the time spent hovering over the picture. The client sends a request to the backend to the server to store this data.

#### User Story 24:

##### System Shortens a Posted URL

Taylor swift has a website where she has posted her tour dates/locations, as well as other links to buy tickets. She enters Members Only and makes a post containing the link to that web page. The system shortens the web page by storing the actual link in a database along with a generated shortened hash link that it is mapped to. The shortened hash link of the website is posted instead of the link. When someone selects the shortened hash, the system will redirect the user to Taylor Swift's website.

#### User Story 25:

##### Admin Adds a Hashtag to a Post

David is browsing his Members Only feed when he is struck with inspiration to write some poetry. He selects the button labeled "Post Some Text" in the top right hand corner, and a text box appears. He types in a beautiful haiku, and selects "Submit". The post is created on his feed, his account credited with 5 points, and he goes about his day. All thirty-three thousand of David's followers see his post and comment things such as "wow" and "great work" and "we should really have a pizza party". An admin sees his post due to its popularity and decides to add some hashtags no make it more findable. The admin selects the "add hashtag" button on the admin view, and a text box appears where the admin can add comma separated tags to the post. The admin types in "Haiku, poem, potato" and selects the "Submit" button, which is located below the text box popup. The tags are invisibly added to the post and only admins can see them.

#### User Story 26:

##### Idol Interacts with Members Only Similarly to a Member

Taylor Swift is in the mood for some poetry. She goes to the search bar on the right side of her feed and types "haiku poetry" and presses the enter key. Her feed filters all public posts and displays those with the contents or tags containing "haiku" and "poetry". These posts are sorted on her feed in chronological order with the newest first. David's poetry from User Story 29 is the most recent post and as such it shows up first. Taylor reads it and likes it, so she selects the comment icon in the top right of the post and types "Luv it <3" into the text box that appears. She selects the "Submit" button below the text box and the comment is posted. Her account is not credited with points as she is an idol.

#### User Story 27:

##### Member Updates Their Profile Information

Thomas decides that his old life motto is no longer relevant after finding out there will not be a pizza party at the end of 320. From his feed, he selects "My Profile" then "Settings". Under the "Profile Description" header he edits the text in the text box from "Life is great" to "Life is pain". He scrolls down to the bottom of the page and selects "Submit". His description is saved and he is taken back to his profile. He then selects the "Update Account Information" button on the top right of the page. Thomas is then prompted with an identical looking page to the user registration one in User Story 1. Thomas fills in his information as described in user story 1 and selects the submit button. Thomas' information is verified and is updated in the database.

#### User Story 28:

##### Owner Creates an Owner Account

A Member's Only Owner is looking to add another Owner due to intense workload of being an Owner on such a widely popular site. The Owner navigates to the Create Owner button on the side and selects it. Similar to [User Story 21](https://docs.google.com/document/d/1qdSrnl0dcFOTCqcLgi-09uQhKpomI5Yv6sc56DdlMvI/edit#heading=h.haou9bje3ffr), The Owner fills in the credentials for this new Owner account, meaning the new Owner's email and Password, and hits submit. The system processes the request and creates an Owner account with those credentials.

#### User Story 29:

##### Member Adds a Filter to Their Photo

Kumble decides to edit a photo he previously posted. From his feed, he selects the "My Profile" button in the top right of his screen and is taken to his profile page. He scrolls down the posts on his profile which are in the center of his profile page in the same layout that his feed is. He locates his photo and selects it, bringing up the editing window. It shows his photo in the center and a scrollable list of filters on the right side. He finds the pepsi can filter and drags it onto his image. He selects the "Submit" button at the bottom of the screen and the photo us updated.

#### User Story 30:

##### Member Unfollows Another Member

Kumble has decided he has seen enough of his sister-in-law Tracy's crappy poetry. He decides to unfollow her, and as his account it set to see posts only from those he follows, he would stop seeing her posts. From his feed, he selects her name, which is at the top of her most recent post and is taken to her profile. He selects the "Unfollow Member" button, and the text under her profile slogan changes from "You are following this Member" to "You are not following this Member" and the text on the button he just selected changes from "Unfollow Member" to "Follow Member". He then selects the "My Feed" button directly above that and is taken back to his feed, where he is no longer subjected to her awful writing on a daily basis.