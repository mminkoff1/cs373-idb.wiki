These stories inspired us to create GameLookup. We saw that many gamers (both new and experienced) had problems when it comes to searching for these types of details and we figured out a solution. Most of these stories were told before the project was underway and lead the way for the organization of the website. Some, however, were told during the development, but these stories would have guided us in the real world.

The estimations/actualizations are based on how long it took us to implement each feature.


## Stories:

### _"As a user, I want to know what other games a character appears in."_
Estimation: 3    
Actual: 3    
This story inspired us to include the "Appears In" and the "Franchise" columns on the character page. Originally this entire vertical was meant for genres, but when this story appeared, we changed it since there are more users out there that are curious about the character rather than the genre.

### _"As a 90's child, I would like to show my younger brother the types of games I played growing up. I need to know games that came out in a particular year or decade."_
Estimation: 1    
Actual: 1    
From this story came the "Year" column for both the game and the publisher. Our API had this information available to us so it only took us to pull from it and put into our database. A simple implementation.

### _"As a user, I want to know what other games a certain publisher makes."_
Estimation: 2    
Actual: 2     
This is a very typical user story that we knew we had to implement before the the website was even started. Our API that we pulled from had this information available. We link the games from the particular publisher page.

 
### _"As a user, my character that I thought was a male, just had a baby. Is there a way to know what gender my character is?"_
Estimation: 1/2    
Actual: 1/2     
This funny little story actually lead way to a simple addition of including a gender column on our new character table.
 
### _"As a grader, I would like to ensure y'all's website's user tests work."_
Estimation: 3     
Actual: 4   
This is a very straightforward story that lead us to create a button to run our unit tests. This portion took us awhile to implement as a problem of deploying the site came up that required all of our attention and we needed to take an extra day to implement the button.
 
### _"As a user, I want to be able to use the website on my phone when I am at GameStop looking for new games."_
Estimation: ALL   
Actual: ALL   
Since we live in a mobile world, we wanted to ensure that everything we put up on the site was compatible with a mobile version. This was an on going issue we addressed until the site was complete. When this story emerged, we had already been making sure a user was going to be able to access the site with ease while on the go. 
 
### _"As a developer, I would like to use your resources on my own game website."_
Estimation: 2    
Actual: 2    
All our code is on a public repo on Github. A link can be found on the about page to the repo. This story lead the way to that link. Helping other developers is something we love to do! 
 
### _"As a user, I need to be able to find a certain game quickly, without having to look through tons of games."_
Estimation: 3     
Actual: 3    
We created a search function that searched through our database and allowed for quick access to the information for games, publishers, and characters.
 
### _"As a new gamer, I want to know about a  publisher that has begins with a R...or is it a E...I'm not sure, tbh."_
Estimation: 1     
Actual: 1    
We created a function that filters the search results with AND and OR so that it makes the search easier to navigate and more precise for what the user is looking for.

### _"As a new gamer, I'm not ready for horror games, so I'd like to know what theme my game falls under."_
Estimation: 4    
Actual: 4     
This story was what led us to initially have a genre/theme vertical. As the project moved forwards, we realized that this story could be satisfied better if it was a column on the game table. Thus, we scraped the vertical and implemented the new column. We had to then dig through the API to retrieve the data for our database. 
 
### _"As a hiring company, I would like to know that the team can document a project in an organized and correct way."_
Estimation: 5      
Actual: 5     
This story is a theoretical one, as the documentation was a requirement. But as a group, we came together to realize that this could be a very realistic story and put a lot of attention towards the documentation and the about page. We have documented just about everything and made sure our about page was easy to navigate and had links to everything we thought an employer would like to know.
 
### _"As a user, I would like a website that is fun to use!"_
Estimation: 6    
Actual: 6    
This story led us to create a splash page that screamed "I AM FUN". It also took us longer since we needed to learn a lot of new stuff that allowed us to create such a splash page.
 