## MongoDB + Node.js + Express.js boilerplate by Sam Slover
https://github.com/sslover/node-express-api-boilerplate

## Adjusting app.js file
Since I'd already installed MongoDB using instructions on the MongoDB wiki, I had to adjust Sam's instructions a little because I kept getting an error (like this one: http://stackoverflow.com/questions/34232766/mongodb-lib-server-js235-process-nexttick-getaddrinfo-enotfound-error). 

His step 10 says: 

"Get the Heroku MongoLab connection string into an .env file.

Your connection string to MongoDB will now be in a .env file now (go have a look at the .env file). Your app connects to this database in the app.js file:
`app.db = mongoose.connect(process.env.MONGOLAB_URI);`"

But the other MongoDB instructions said to set the file path to `/data/db`. So in the app.js file, I changed 
`app.db = mongoose.connect(process.env.MONGOLAB_URI);`
to
`app.db = mongoose.connect('mongodb://localhost/data/db');`

## Start and stop server
`npm start` and Ctrl + C
 
## Combining with Twilio
Sam's 2nd tutorial: https://github.com/sslover/designing-for-data-personalization/blob/master/week10/Twilio-SMS-setup.md

## Editing the .env file
There's probably a better way to this, but I had to show all hidden files. I followed instructions on this page for Terminal aliases: http://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/
