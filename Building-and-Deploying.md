# Building and Deploying
All the building and deploying process is done with [yarn](https://yarnpkg.com).

## Building and Developing
To build all the website in _development mode_, run `yarn start`. This will call all the dependencies, build the project, and open the website where you can see in real-time in your local enviroment the changes.

The website will be accesible at http://localhost:3000/ while you don't kill the console process. Check the [create-react-app repo](https://github.com/facebook/create-react-app#create-react-app--) for more info.

To create a _production_ ready website, run `yarn build`.

## Deploying
To deploy to the live website by [GH-pages](https://pages.github.com/) at [here](https://roborregos.github.io/RoBoSearch-WebUI/), run `yarn deploy "commit_message"`. This effectively creates a production ready bundle with `yarn build` and push it to the repository's gh-pages branch. Check how this is done [here](https://create-react-app.dev/docs/deployment/#github-pages).

Please note that, if you have commit permission, calling `yarn deploy` will immediately deploy to the live website.