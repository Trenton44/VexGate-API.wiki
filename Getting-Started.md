# Getting Started (Under Construction)

Alright, there's gonna be quite a few steps here, so bear with me, and I'll make this as painless as possible.

## Step 1: Install the Dependencies
You will need the following installed to run this server:
* [Git](https://git-scm.com/downloads)
* [Node.js & Node Package Manager (NPM)](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

## Step 2: Install the Server
Clone this repository to your local pc

`git clone https://github.com/Trenton44/Fastify-Destiny.git`

Run `npm install`

Open your terminal, and in the root folder of this project, run the following commands:

`curl https://raw.githubusercontent.com/Bungie-net/api/master/openapi.json > bungie-api/openapi.json`
`curl https://www.bungie.net/Platform/Destiny2/Manifest/ > bungie-api/manifest.json`

this will pull the latest manifest file and openapi spec from bungie.

