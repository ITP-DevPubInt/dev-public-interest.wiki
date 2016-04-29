## Setup instructions
https://gist.github.com/adamgibbons/cc7b263ab3d52924d83b

you should be able to go to http://localhost:27017/ and get this message:
"It looks like you are trying to access MongoDB over HTTP on the native driver port."

## To kill
Or on Mac OS X
* Find PID of mongod process using $ top
* Kill the process by $ kill <PID> (the Mongo docs have more info on this)

http://stackoverflow.com/questions/11774887/how-to-stop-mongo-db-in-one-command

## MongoDB + AWS documentation
* Quickstart: https://docs.aws.amazon.com/quickstart/latest/mongodb/welcome.html
* Best practices: https://d0.awsstatic.com/whitepapers/AWS_NoSQL_MongoDB.pdf
