### MAL API Diagram

![Basic API Diagram](https://www.gliffy.com/go/publish/image/11240533/L.png)

The basic flow is a user will go to index.html and then request a username. It will pass through to node which will then forward a request to the official MAL API. NodeJS receives a XML document and passes it back to index.html. From there we use Javascript to parse the XML into a HTML Table. 

Here is what the XML looks like:
http://myanimelist.net/malappinfo.php?u=emchamp&status=all&type=anime

The call in index.html is getUserListResults()
https://github.com/EMChamp/MALTestAPI/blob/master/views/index.html

This gets passed to the /api/userlist endpoint in the nodejs file (code starts with app.post('/api/userlist', )
https://github.com/EMChamp/MALTestAPI/blob/master/server.js