Welcome to the real-time-chat wiki!
## Requirements
1 Any streaming server(redis,slanger,kafka etc).

2 You should have install nodejs.

### Proceedure
Download and install the steaming server for 
* Radis,
Follow the installation instructions found in the link https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04. After the installation you can start the server by just running the command redis-server on the terminal if  you are in linux or command prompt if you are using windows.you will find the appropriate command to start your server from the link provided.

* Slanger,
 Follow the installation instruction on https://github.com/stevegraham/slanger. after successfull installation of the server you should start it with the command slanger --app_key 765ec374ae0a69f4ce44 --secret secret -r hostname:6379 .
app_key and secret are the key and password you were provided with from the third party to use in connecting mostly used if you created a pusher app on https://www.pusher.com. But in our case we will not be needing them but because they are mandatory in launching slanger you can create one on your own and use. The hostname is your host can be localhost or 127.0.0.1 depending on which one you are using do replace it there.

* real-time-chat
Clone the project using git clone
cd real-time-chat
with any one the the servers described above running, 
Do ` node socket.js ` to establish the connection between the websocket and the server.
you should see listening on port 3000.
then you can now serve the application with php artisan serv.

## Testing
Test the application by:
Open two browser windows and in each visit the url ` base_url/test `
base url can either be ` localhost:8000 ` or ` 127.0.0.1:8000 ` or infact ` hostname:port/test `
visiting the route/test