# **Getting Started** **(Under Construction)**

The following guide is for setting this project up for development environments.

## Step 1: Dependencies
You will need the following installed to run this server:
* [Git](https://git-scm.com/downloads)
* [Node.js & Node Package Manager (NPM)](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

## Step 2: Install
Clone this repository to your local pc

`git clone https://github.com/Trenton44/Fastify-Destiny.git`

Navigate to the root folder of the project and run `npm install`

In the root folder, open your terminal, and run the following commands:

`curl https://raw.githubusercontent.com/Bungie-net/api/master/openapi.json > bungie-api/openapi.json`

`curl https://www.bungie.net/Platform/Destiny2/Manifest/ > bungie-api/manifest.json`

this will pull the latest manifest file and openapi spec from bungie.

## Step 3: HTTPS Certificate
The Bungie API *requires* an HTTPS connection to connect/authorize with their API. for development purposes, you should be able to run the following command:

`openssl req -x509 -newkey rsa:4096 -keyout localkey.pem -out localcert.pem -sha256 -days 365 -nodes`

this will create a localkey.pem & localcert.pem file, which the server will use for HTTPS encryption.

**NOTE:** If you are outside of development, AKA making your application accessible, you should obtain a CA-signed certificate, like from [Let's Encrypt](https://letsencrypt.org/)

## Step 4: ENV
You're gonna need a .env file with the following variables:
* NODE_ENV=development
* PORT_NUMBER= Port server is hosted on (3000 is a good default)
* HOST= the host IP for the server. (Use 127.0.0.1 for localhost)
* SESSION_STORE_SECRET= a string of 32 characters or greater ([refer here for more options](https://github.com/fastify/session#secret-required))
* COOKIE_NAME= Whatever you want your session cookie to be named.
* HTTPS_KEY_PATH= filepath to your .pem key file, for HTTPS
* HTTPS_CERT_PATH= filepath to your .pem cert file, for HTTPS

Additionally, You will need the follwing variables, which will be filled with data from the [Application Portal](https://www.bungie.net/en/Application)
Refer [here](https://github.com/Bungie-net/api/wiki/Bungie.net-Application-Portal) for more info about the Application Portal options.

* BUNGIE_API_KEY=
* BUNGIE_CLIENT_ID=
* BUNGIE_CLIENT_SECRET=

