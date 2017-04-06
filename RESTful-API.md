## Our API
Our API will be implemented in the coming phases of this project. We aim to make it fast, efficient, and developer-friendly that will make it easy for a developer to find the information you are looking for. We will document our API with Apiary.

## Apiary
Apiary is a framework that helps us create and setup an API for our database, so that after we create all of our categorized information sections, we are able to create an API that will document and share the data that we have organized so that we or others may use it in a simplified fashion. We have not yet implemented this into our project yet because we are still in the first phase of the project that deals with only static development. However when we do begin to incorporate more database information and continue to expand our website to allow for dynamic setups, we will need Apiary to document and create an API for further usage. The Apiary service allows us to blueprint our API so that we can design it in a clean and understandable way because it eases setup by staying open source and readable to all, while also being developer friendly to cater to real software engineering issues and developments. Further, Apiary also gives us a setup to allow us to prototype our desired API as well as allowing us to update to project what other needs or specifications that we made need for whatever goals we decide to set. Apiary is also set up pretty seamlessly with other technologies as it is synced nicely with GitHub and the terminal so that we can keep track of changes and preview updates that could affect our product. Finally Apiary also includes a design that allows us to easily document the functions that our API may implement so that our code stays clean and readable for future uses. Documentation remains one of the most important aspects of API and it will keep the goals of the program coherent with the applications of our API.

## Our Current 'Partners'
Currently, we are pulling our information from these RESTful APIs:

    https://developer.valvesoftware.com/wiki/Steam_Web_API
    http://www.giantbomb.com/api/documentation
    https://igdb.github.io/api/about/welcome/

## Examples of Getting Information from Our Site
Our API will allow you to search through our entire database, bring up a list of all our games, characters, and publishers, and even allow you to search through specific games, characters, and publishers. Below are examples of how this will look:

### To Search Through Our Entire Database

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Results": [
        {
          "type": "Game",
          "title": "Test game",
          "route": "/games/1234",
          "image": "image source"
        },
        {
          "type": "Publisher",
          "title": "Test Company",
          "route": "/publishers/1234",
          "image": "image source"
        },
        {
          "type": "Character",
          "name": "PersonA",
          "route": "/characters/1234",
          "image": "image source"  
        }
      ]
    }

### To Search Our Database for a List of Games
Here is an example of looking for all games:

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Games": [
        {
          "id": 1234,
          "title": "Test game",
          "publisher": "Company 1",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234"
        },
        {
          "id": 1235,
          "title": "Tester game",
          "publisher": "Company 2",
          "theme": "Adventure",
          "year published": "2000",
          "average player score": "1234"
        }
      ]
    }

### To Search Our Database for a Specific Game
Here is an example of looking for a specific game:

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Game": [
        {
          "id": 1234,
          "title": "Test game",
          "publisher": "Company 1",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234"
        }
      ]
    }

### To Search Our Database for a List of Publishers
Here is an example of looking for all publishers:

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Publishers": [
        {
          "id": 642,
          "title": "testcompany1",
          "year founded": "2000",
          "country": "country A",
          "website": "testweb.com",
          "number of games": 12
        },
        {
          "id": 212,
          "name": "testcompany2",
          "year founded": "2014",
          "country": "country B",
          "website": "testweb2.com",
          "number of games": 234
        }
      ]
    }

### To Search Our Database for a Specific Publisher
Here is an example of looking for a specific publisher:

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Publisher": [
        {
          "id": 642,
          "title": "testcompany1",
          "year founded": "2000",
          "country": "country A",
          "website": "testweb.com",
          "number of games": 12
        }  
      ]
    }

### To Search Our Database for a List of Characters
Here is an example of looking for all characters:

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Characters": [
        {
          "id": 1,
          "name": "Name 1",
          "gender": "female",
          "franchise": "Franchise A"
          "location": "In Game Location",
          "first game": "Game A"
        },
        {
          "id": 2,
          "name": "Name 2",
          "gender": "male",
          "franchise": "Franchise B"
          "location": "In Game Location",
          "first game": "Game B"
        }
      ]
    }

### To Search Our Database for a Specific Character
Here is an example of looking for a specific character:

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Character": [
        {
          "id": 1,
          "name": "Name 1",
          "gender": "female",
          "franchise": "Franchise A"
          "location": "In Game Location",
          "first game": "Game A"
        }
      ]
    }

### To Search Our Database for a Specific Game with a list of character(s)
Here is an example of looking for a specific game with a list of character(s):

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Character": [
        {
          "id": 1,
          "name": "Name 1",
          "gender": "female",
          "franchise": "Franchise A"
          "location": "In Game Location",
          "first game": "Game A"
        }
      ],
      "Game":[
        {
          "id": 1234,
          "title": "Test game",
          "publisher": "Company 1",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234"
        }
      ]
    }

### To Search Our Database for a Specific Game with a list of publisher(s)
Here is an example of looking for a specific game with a list of publisher(s):

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Publisher": [
        {
          "id": 642,
          "title": "testcompany1",
          "year founded": "2000",
          "country": "country A",
          "website": "testweb.com",
          "number of games": 12
        }  
      ],
      "Game":[
        {
          "id": 1234,
          "title": "Test game",
          "publisher": "Company 1",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234"
        }
      ]
    }

### To Search Our Database for a Specific Publisher with a list of game(s)
Here is an example of looking for a specific game with a list of game(s):

    Response
    200

    Headers
    Content-Type:application/json

    Body

    {
      "Games": [
        {
          "id": 1234,
          "title": "Test game",
          "publisher": "Company 1",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234"
        },
        {
          "id": 1345,
          "title": "Test game2",
          "publisher": "Company 1",
          "theme": "Action",
          "year published": "2004",
          "average player score": "1432"
        }  
      ],
      "Publisher":[
        {
          "id": 642,
          "title": "testcompany1",
          "year founded": "2000",
          "country": "country A",
          "website": "testweb.com",
          "number of games": 12
        } 
      ]
    }