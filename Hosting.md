# Setting Up the GCP Server

Our team first had to decide which cloud service to use between Google and Amazon. We did not have much experience with either service, and had just gone to a meeting with Google. We decided to go with Google, and we do not regret it. The service was fairly easy to set up. We were able to secure a coupon from our professor, which provided us with 100 dollars free hosting for a year, which was more than enough to host the simple website for this project. The coupon was easily redeemed, and after this, the project and console interfaces were available. In order to setup the new project, we chose a name, and a repository to put the source code in, which was fairly easy to figure out. The first step was going through the Google tutorial in order to set up a repository that would be used to hold all of our Flask data and web application data. Google provides a nice console interface in which you can edit your website code and deploy it right from the console on a local webpage provided by Google.

## Getting a Free Domain

In order to progress further, our team had to register a free domain on Namecheap.com, which was decided to be Gamelookup.me. After registering this domain, we used Google services in order to link our new website code with our newly acquired domain name. From this point, after deploying our code on GCP, the code would actually render well on our acquired domain. We had to change the nameservers on our domain's hosting website in order for Google to be able to link to it, but all of these IP addresses were provided by Google's cloud services.

After this, we had to link Google cloud with our Github repository so we could easily push and pull code being worked on by other team members. This was fairly easy to do, and we could also just clone our Github repository on the virtual console provided by Google. After this, we could set up a new branch and do any work that was needed to be done.

## Flask

Over all, Google provided a fantastic interface for hosting and developing our website. Google also provided us with default Flask environment in order for us to jump right in to the python microframework. We could use Flask to layout our website in certain directories in order for each link to follow the right path. Using Flask, we had our main.py file on Google Cloud that would dictate exactly where each link would go, including truncating the .html part of all the links. Also, inside of our app directory, we could set up a static and templates folder. The static folder held css, images, and javascript which were all served statically thanks to GCP. Templates included our HTML files that could easily reference any static files it needed to. Using these default folders, the layout of our website was easily designed and deployed.

# Connecting to Database
With Google Cloud Platform, connecting to PostGreSQL requires a flex environment that uses SQLAlchemy to create a database connection rather than an engine import. To do this we create an app that connects to the database so that we can create a session to query, insert, or delete entries in our database.
