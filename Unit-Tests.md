## The Tests

To tests our data, we connect to our database with a setup function, and with the database, we add certain values to our database, so that we can check that the value is correctly inputted in. Afterwards, we commit, the change, and query it, asserting that the model that we queried is the same as the model that we inserted into the database.

## The Web Button

On our about page, on our website, we included a button that allows users to test our test cases, with an output showing the passing tests and the time taken. This button is maintained through a page that uploads the result of a tests.py python script, and we use HTML in coordination with AngularJS libraries to display dynamic data.

