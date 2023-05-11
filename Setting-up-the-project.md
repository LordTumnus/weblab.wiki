## Cloning the repo
Even though you can download the latest [tag](https://github.com/LordTumnus/weblab/tags) and make your changes locally, it is recommended that you use git to clone the `main` branch. Doing so will allow you to fetch the latest changes, and to create branches and pull requests if you want to contribute.

Once you have installed Git (you can follow [this guide](https://github.com/git-guides/install-git) if you haven't installed it yet), open a terminal in the folder where the project will reside, and type

```bash
git clone https://github.com/LordTumnus/weblab.git
```

## Downloading the dependencies

This project makes use of many external open source libraries. If they were included as part of the repo, its size would be gigantic. Instead, you'll need to install them locally using [npm](http://npmjs.com/). For that, you'll first need to have [Node.js](https://nodejs.org/en/download/) (which comes with **npm**) installed on your computer.

Once installed, open a terminal at the project root, and type the following commands:

```bash
$ cd +weblab/source
$ npm install
```

This might take a while. This will install the dependencies (which you can check in the [package.json](https://github.com/LordTumnus/weblab/blob/main/%2Bweblab/source/package.json) file) in a folder called `node_modules`. 

While developing new components you can install more dependencies. You'll probably find the command to install those dependencies in their project source. It should look similar to this

```bash
# Remember to be inside +weblab/source !
$ npm install new_dependency
```
If you want to contribute your new component, make sure to commit the changes to the **package.json** file.

## Rebuilding the project

The project uses [rollup](https://rollupjs.org/) to bundle the source files into one single file:  `+weblab/source/dist/index.js`. Every time you make changes to the source code, you'll need to rebuild the project.

```bash
$ npm run build
```

You can also change the config used by rollup when building the project by modifying the [configuration file](https://github.com/LordTumnus/weblab/blob/main/%2Bweblab/source/rollup.config.js)