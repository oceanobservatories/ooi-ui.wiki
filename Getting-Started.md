#OOI Science User Interface
You can access all the code from [OOI-UI](https://github.com/asascience-open/ooi-ui).


## Setup 
Preliminary requirements in order to run the UI.
### python
1. Create new virtual environment: mkvirtualenv newname
      *Activate or switch virtual environment: workon newname(othername) 
2. Pip install requirements in requirements.txt: /ooi-ui$ pip install -r requirements.txt

### JavaScript
1. Install Node.js: [Nodejs](http://nodejs.org/)
      *Node.js comes with Node Package Manager(npm). Npm installs additional
      packages for node.js.

2. Install Packages for Node:
     $ npm search (package): This will return a list of available packages.
     $ npm install (package): To install package 

3. Install bower: 
      bower requires Node and npm and Git  
      Global install recommended: $ npm install -g bower
   
4. Install bower components:
      In /ooi-ui/ooiui/science$ bower install
      This will install all required JavaScript libraries in static/components in order to run the UI.


#### To run
In /ooi-ui/ooiui/science$ python app.py
[Click here](http://localhost:5000/)
 
 

