
# Prerequisites
I will assume you are a beginner and have included links to get started and get some background knowledge. If you are already experienced and just want to know how to do particular things, just skip ahead!
## Compulsory
* Operating System : Tutorial is designed for Linux/Mac OS users to follow along. (But you can definitely do this project on a Windows PC, you might have to do a bit of googling though)
* Docker - Head over to [Getting Started](https://www.docker.com/get-started) and follow the instructions to set this up.
* Node and NPM - Here is a useful tutorial for beginners [Node JS Tutorial ](https://codeforgeek.com/node-js-tutorial-step-by-step/) shows how to install Node JS for Mac OS and Ubuntu. It is a good read for beginners to learn about Node JS, but all you need to start is skip to **Installing Node in Your Operating System**.
* AWS  - Go to [AWS](https://aws.amazon.com/) to make a free account. Note that AWS is just one of the options for what we are trying to do (deploy a Docker image on Cloud), there are many providers such as Azure, Google Cloud. Check out this [Cloud Computing ](https://www.guru99.com/cloud-computing-for-beginners.html) link to know more about Cloud Computing Solutions and why it is important to create Enterprise Solutions today!
 
## Nice to have
* Git and [Github](https://docs.github.com/en/github/getting-started-with-github/set-up-git) : Version Control System ( Think of this as DropBox for Programmers. Git is a version control system for projects and Github allows you to store your git projects).
# Lets Get Started ! 

Open the Terminal. First create a directory for our project. Replace <project_name> with a name of your choice. Then go inside the directory using cd. We are now inside our completely empty project folder.
```
mkdir <project_name>
cd <project_name>
```
Now we will initialise a Node JS Project using NPM (Node Package Manager). 
## What is NPM?
NPM allows us to manage all the dependencies (libraries we use) in a Node JS project. NPM uses a file called package.json to manage our project dependencies. This is something we have to create. 
To initialise a project we use the following command to create our package.json file.
```
npm init -y
Wrote to ~/project_name/package.json:

{
  "name": "project_name",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```
What we can see is that a package.json file has been created with some basic details. The  `npm run` command results in the following output.

```
Lifecycle scripts included in project_name@1.0.0:
  test
    echo "Error: no test specified" && exit 1
```

As can be seen, this is a script which was in the package.json generated. The default script included is test (which doesnt actually do anything either!), so a new script needs to be specified to actually start the server. The command to start the server is `node index.js` (This means the node engine runs index.js file containing the server logic). Open the package.json file and add this key value to scripts. 

This is what the package.json looks like now
```
{
  "name": "project_name",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "^4.17.1"
  }
}
``` 
Now open you index.js file and paste the following code
```
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```
## Boilerplate Code Explained
The code above starts a Node JS server on your device localhost(127.0.0.1) listening to requests on port 3000. 

Go ahead and run `npm start` to start the server

