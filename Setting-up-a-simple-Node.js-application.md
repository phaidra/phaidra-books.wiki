Back to [[Home]].

***

# Setting up a simple Node.js application

 The following documentation was created based on <a href="https://www.tutorialspoint.com/nodejs/nodejs_environment_setup.htm" target="_blank">these instructions.</a> 

  
* Install Node.js (<a href="https://nodejs.org/en/download/" target="_blank">Download</a>). 
 
* Create a folder for your application and save in there the file `main.js` with the following content: 
 <pre class="brush: javascript; toolbar: false;"> /* Hello, World! program in node.js */ console.log("Hello, World!") </pre> 
 
* Open your command line window or terminal and change the directory to the directory of your application. 
 
* Execute the command `node main.js`
 This should prompt `Hello, World!` in your terminal window. 
  To host a first webpage I used <a href="https://www.tutorialspoint.com/nodejs/nodejs_first_application.htm" target="_blank">these instructions</a>. 

  
* Change the content of main.js to the following code: 
 <pre class="brush: javascript; toolbar: false;"> var http = require("http"); http.createServer(function (request, response) { // Send the HTTP header // HTTP Status: 200 : OK // Content Type: text/plain response.writeHead(200, {'Content-Type': 'text/plain'}); // Send the response body as "Hello World" response.end('Hello World\n'); }).listen(8081); // Console will print the message console.log('Server running at http://127.0.0.1:8081/'); </pre> 
 
* Execute the command `node main.js`
 This should prompt `Server running at http://127.0.0.1:8081/` in your terminal window. 
 
* Open the url `http://127.0.0.1:8081/` in your browser. It should show a `Hello World` page. 
  A short explanation of the code:  
* In the first line the `http` module is included, which provides the functionality of the http server. 
 
* Then a server is created that listens to the port 8081. 
 
* The server provides a function with the parameters `request` and `response`. The `response` parameter is used to some text to the webpage that is hosted by the server. 
 

***

Back to [[Home]].