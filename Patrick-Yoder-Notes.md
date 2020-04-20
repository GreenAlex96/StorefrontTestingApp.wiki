**4/18/2020**

I set up my desktop to be able to run the server and access the website. My other computer is a laptop that is pretty slow, so it was inhibiting my ability to work.  I initially had trouble setting it up but then realized that Jenkins was taking up my localhost:8080 and preventing me from starting the PHP development server. Afterwards, I had to register a few users at different user level for testing purposes. This proved to be a little more difficult than anticipated due to having to set up my PHP to send emails through a mail server to register properly. I settled on editing the database instead, which was quicker and made sure I could set the accounts as admins.

The last thing I did was begin work on designing a slideshow to put on a new homepage.

**4/19/2020**

I created a homepage which contains only a slideshow of three images at the moment. The slideshow has previous image and next image buttons and dot selectors below. Each image also has a caption associated with it. The caption is white text on a semi-transparent black background at the bottom of the image.

The logo button on the navbar and logging in both now redirect to the homepage instead of the product list. Due to this, I added a new product list button on the left side of the header, right next to the logo.

I also looked into the email verification system. After configuring my PHP and xampp mail settings, I no longer had any errors on the website. However, I still was not receiving any emails from trissentialbugsite@gmail.com. After diving into the debug log, I noticed that the Gmail server was returning a "Bad Credentials" error. I checked the username and password to see if it was entered correctly and after verifying that I was a bit lost. Luckily, Google had a help article about sending mail through their mail server and it suggested allowing "Less Secure Apps" to access the Google Account. I enabled that and it began working. The link that was being sent was tied to a server that is no longer active, so I changed the link to be based off of localhost:8080 for local testing purposes.

________

Word count: **378 words**