# Understanding Aspine
If you want to contribute, or just understand the Aspine project you are in the right place.

### /public
This is where all user accessible assets like our index.html are
### serve.js
This script where the server is run, it interacts with the client and handles all HTTP(s) requests.

It uses the following libraries:
* [express](https://expressjs.com/en/3x/api.html)
* [body-parser](https://www.npmjs.com/package/body-parser) (Used as bodyParser)
* [express-session](https://www.npmjs.com/package/express-session) (Used as session)
* [http](https://nodejs.org/api/http.html)
* [socket.io](https://socket.io/docs/) (Used as socket)
* [fs](https://nodejs.org/api/fs.html)
* [https](https://nodejs.org/api/https.html)