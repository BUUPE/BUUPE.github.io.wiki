## Installation

Before cloning the rep, make sure you have the following installed on your machine:
- [Node.js](https://nodejs.org/en/)
- [Yarn](https://yarnpkg.com/)

Once that's done, clone the rep using `git clone` and cd into that directory before continuing. 

## Setup

Once you are inside the rep, you'll need to install all the required dependencies in order to run the code on your local machine:
- `npm i express dotenv --save`
- `npm i react-bootstrap bootstrap --save`
- `npm i @fortawesome/fontawesome-svg-core  @fortawesome/free-solid-svg-icons @fortawesome/react-fontawesome @fortawesome/free-regular-svg-icons @fortawesome/free-brands-svg-icons --save`
- `npm i @sendgrid/mail --save`
- `npm i axios --save`
- `npm i body-parser pg --save`
- `npm i reactstrap react react-dom react-router-dom --save`
- `npm i recompose --save`
- `npm i react-big-calendar moment --save`

**OR**
- `npm i react-bootstrap bootstrap reactstrap react react-dom react-router-dom express dotenv body-parser pg axios recompose react-big-calendar moment @sendgrid/mail @fortawesome/fontawesome-svg-core  @fortawesome/free-solid-svg-icons @fortawesome/react-fontawesome @fortawesome/free-regular-svg-icons @fortawesome/free-brands-svg-icons --save`


## Configure variables
Since the app requires database access to run, along with other sensitive data, you'll need to configure a .env file so that the back-end can connect correctly to what it requires.

In order to do this, you should first create a test.env file in the main directory for the project, then proceed to rename it to .env as seen bellow:
- Windows `rm test.env .env`
- Linux/macOS `mv test.env .env`

Finally, open up this new file with your preferred code-editor and paste the needed data. To get this data contact one of the codeowners.

## How to Run
In order to run the local code (ie: just the front-end) open whatever terminal you prefer, navigate to the project folder, and run `yarn start`, this will open the react-app at localhost:3000. 

If you want to run any back-end code, including fetching from databases etc, you'll need to open another terminal, navigate to the folder and run `yarn server`. This will allow for instant updates for both front-end and back-end.

## Next Step
Once you have everything ready, move onto setting up `git flow`, the tutorial for that can be found in the How to Contribute guide.