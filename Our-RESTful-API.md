## Our API
Our API will be implemented in the coming phases of this project. We aim to make it fast, efficient, and developer-friendly that will make it easy for a developer to find the information you are looking for. We will document our API with Apiary.

## Apiary
Apiary is a framework that helps us create and setup an API for our database, so that after we create all of our categorized information sections, we are able to create an API that will document and share the data that we have organized so that we or others may use it in a simplified fashion. We have not yet implemented this into our project yet because we are still in the first phase of the project that deals with only static development. However when we do begin to incorporate more database information and continue to expand our website to allow for dynamic setups, we will need Apiary to document and create an API for further usage. The Apiary service allows us to blueprint our API so that we can design it in a clean and understandable way because it eases setup by staying open source and readable to all, while also being developer friendly to cater to real software engineering issues and developments. Further, Apiary also gives us a setup to allow us to prototype our desired API as well as allowing us to update to project what other needs or specifications that we made need for whatever goals we decide to set. Apiary is also set up pretty seamlessly with other technologies as it is synced nicely with GitHub and the terminal so that we can keep track of changes and preview updates that could affect our product. Finally Apiary also includes a design that allows us to easily document the functions that our API may implement so that our code stays clean and readable for future uses. Documentation remains one of the most important aspects of API and it will keep the goals of the program coherent with the applications of our API.

## Our Current 'Partners'
Currently, we will be pulling our information from these RESTful APIs:

https://developer.valvesoftware.com/wiki/Steam_Web_API
http://www.giantbomb.com/api/documentation
https://igdb.github.io/api/about/welcome/

These APIs will give us information on the following categories: TODO: need?

## Examples of the Future
Our API will allow you to search through our entire database, bring up a list of all our games, genres, and publishers, and even allow you to search through specific games, genres, and publishers. Below are a few examples of how this will look:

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
          "type": "Genre",
          "title": "Test Genre",
          "route": "/genre/1234",
          "image": "image source"
        }
      ]
    }

### To Search Our Database for a List of Games/Publishers/Genres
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
          "number of players": "2",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234",
          "systems": "systems"
        },
        {
          "id": 1235,
          "title": "Tester game",
          "number of players": "1",
          "theme": "Adventure",
          "year published": "2000",
          "average player score": "1234",
          "systems": "systems"
        }
      ]
    }

### To Search Our Database for a Specific Game/Publisher/Genre
Here is an example of looking for all games:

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
          "number of players": "2",
          "theme": "Action",
          "year published": "2000",
          "average player score": "1234",
          "systems": "systems"
        }
      ]
    }