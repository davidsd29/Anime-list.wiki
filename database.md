## Database choice

For my database, I looked at MongoDB and Mongoose. Both were easy to use and efficient to work with. Why I still chose MongoDB was because the error handling was easier to solve/find than with Mongoose. I found debugging with Mongoose quite difficult and with MongoDB I could easily find help on the internet. 

## Conection

I made my DB connection using an async function. To keep my data secure I use a dotenv file. To make sure my connection is made, a console log is made showing that connection has been made to the database.


## Collection
In my database I have made several collections. I did this because I collect several information that do not belong together. I have 2 different collections named Animes and Users.

<img width="180" alt="db collection" src="https://user-images.githubusercontent.com/22005581/174609476-1072b799-cbc4-4453-8be0-8feeb86565e3.PNG">

### Animes
 
In my animes collection I have the following data:

* slug : string
* name: string
* tumbnail: string
* rating: int32
* like: boolean
* episode: int32
* storyline: string
* genres: array > string

<img width="511" alt="collection anime" src="https://user-images.githubusercontent.com/22005581/174609514-5b738eef-d2b7-4fb3-930d-07378db5a715.PNG">


The users can lose enough information about the anime. The picture, name, number of episodes, a description of the anime and what they think about the anime.

### Users

In my users collection I have the following data:

* name: string
* username : string
* tumbnail: string
* email: string
* description: string
* password: string

Users enter their own name and a username. In the application use the user's username but when sending email we prefer to use the user's real name.
