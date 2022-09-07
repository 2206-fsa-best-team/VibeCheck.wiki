# Deployment
## Node Server
Normally when using 'Create React App', you would use a Static Server for production. But since our group used the Google Cloud Vision API, we needed to build out a custom backend for our app. An example of how to do so can be found at [this](https://create-react-app.dev/docs/deployment/#other-solutions) section of the 'Create React App' documentation. For testing locally through node server, you need to create the build file, and run the entry point file for your backend. 

## Heroku
In order to deploy to Heroku, you have have to create an account. Sign up can be found right [here](https://signup.heroku.com/). (Please note that Heroku's services will not be free come Nov. 28, 2022) 

### Deployment using CLI
Originally, our group's projected was hosted from the main branch on one of our team member's local machines. Similar to how you would use git to push your branch to a remote repository, you can use git to push to Heroku. Detailed instructions can be found [here](https://devcenter.heroku.com/articles/git).

### Deployment through GitHub
We figured it would more efficient if the remote repository would automatically deploy to Heroku with every merged pull request. Detailed instructions on how to set that up can be found right [https://devcenter.heroku.com/articles/github-integration](here). Fair warning: this process is not always seamless, so make sure someone is closely watching their Heroku logs to ensure their app is running smoothly.

### Google Cloud Vision API Authentication
Google Cloud Vision API has an unconventional authentication system i.e. does not simply require an API key environment variable. For for information on our implementation of this technology, checkout [this](https://github.com/2206-fsa-best-team/VibeCheck/wiki/Google-Cloud-Vision-API) section of our wiki. There isn't too much information out there about how to authenticate Cloud Vision specifically on Heroku, but check out [this page](https://stackoverflow.com/questions/47446480/how-to-use-google-api-credentials-json-on-heroku) that does a great job outlining how to get through the process. 


