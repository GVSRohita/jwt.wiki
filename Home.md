# JWT token authentication
## Authors:
### Rohita Goparaju 
### Class id: 08
### Lab id: 6_1
### Sahaja Adavelli
### Class id: 01
### Lab id: 6_1

## Introduction:
Jwt authentication using JWT token

## Design/Implementation:
We have followed below steps to successfully complete this lab assignment:

### Step-1:
We make sure all the pre-requisites are ready before start of the project and below are the technologies/languages used:

1. WebStorm IDE
2. Node
3. Npm
4. Expressjs :
* Installation: npm install express
*  Importing: const app= express();
5. Angular
6. JWT:
*  Installation: npm install jsonwebtoken
*  Importing: const jwt= require(‘jsonwebtoken’)
7. Cors: below are commands used
* Installation: npm install cors
*  Importing: const cors = require(‘cors’);
8. Enabling cors: app.use(cors());
9. Also need to setup nodejs for porting

### Step-2:
We have done the required configurations for components in the app.routing.module.ts file

<img width="1080" alt="routing" src="https://user-images.githubusercontent.com/22124420/67131401-25b7c880-f1ca-11e9-9111-c221bcd5c839.PNG">

### Step-3:
We have written below html code for home and login page as below Login.html

<img width="1080" alt="login html" src="https://user-images.githubusercontent.com/22124420/67131407-26505f00-f1ca-11e9-97c8-513dd16e2247.PNG">

* Home.html

<img width="1080" alt="home" src="https://user-images.githubusercontent.com/22124420/67131406-26505f00-f1ca-11e9-8341-f7bb1bde04ca.PNG">

### Step-4:
Our login.components.ts is sending a request to nodejs server using url:http://localhost:4200/api/login for authentication and then it store received response into local storage and navigate to home page along with response data received.

<img width="1080" alt="login ts" src="https://user-images.githubusercontent.com/22124420/67131408-26505f00-f1ca-11e9-8e1c-5616a7081fa4.PNG">

### Step-5:
We are using local storage to get data from login component and sending a request along with “token” for verification using HttpHeaders and receiving payload as a response.

<img width="1080" alt="home ts" src="https://user-images.githubusercontent.com/22124420/67131404-26505f00-f1ca-11e9-9d6c-a6dd98e60525.PNG">

<img width="1080" alt="app js1" src="https://user-images.githubusercontent.com/22124420/67131402-25b7c880-f1ca-11e9-8dfb-4f349e8f66fa.PNG">

<img width="1080" alt="app js2" src="https://user-images.githubusercontent.com/22124420/67131403-26505f00-f1ca-11e9-8084-2a30a7778104.PNG">

## Sample Output

* Login Page:

<img width="1080" alt="Output 1" src="https://user-images.githubusercontent.com/22124420/67131399-25b7c880-f1ca-11e9-9b76-218a83d0fcfb.PNG">

* Home Page:

<img width="1080" alt="Output 2" src="https://user-images.githubusercontent.com/22124420/67131400-25b7c880-f1ca-11e9-84c3-7f2bcfe97854.PNG">

## Contribution:
Along with the team mates **Madhuri Sarda** with class id **21** also contributed for the project for token generation and styling

## Conclusion:
As part of this exercise we gained new technique that is token based Authentication using JWT which we can also use this in our upcoming projects.

