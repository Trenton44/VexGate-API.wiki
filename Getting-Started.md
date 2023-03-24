# **Getting Started** **(Under Construction)**

The following guide is for setting up a development enviornment in linux (Ubuntu 20.04 specifically) enviornments.
Ubuntu versions past 20.04 do not have the libcrypto.so.1.1 file that is necessary for mongodb-memory-server-core. If you plan to use another distro/version, you will need to install this manually.

## Step 1: Dependencies
You will need the following installed to run this server:
* [Git](https://git-scm.com/downloads)
* [Node.js & Node Package Manager (NPM)](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

## Step 2: Install
Clone this repository to your local pc

`git clone https://github.com/Trenton44/Fastify-Destiny.git`

Navigate to the root folder of the project and run `npm install`
Now, run `npm run init`. This will download the openapi specification, and the manifest files for supported languages. Finally, it will download the manifest data and upload it to the mongodb dev server. (This will take a while.)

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
* ORIGIN= this should match the HOST values
* SESSION_STORE_SECRET= a string of 32 characters or grseater ([refer here for more options](https://github.com/fastify/session#secret-required))
* COOKIE_NAME= Whatever you want your session cookie to be named.
* HTTPS_KEY_PATH= filepath to your .pem key file, for HTTPS
* HTTPS_CERT_PATH= filepath to your .pem cert file, for HTTPS

Additionally, You will need the follwing variables, which will be filled with data from the [Application Portal](https://www.bungie.net/en/Application)

* BUNGIE_API_KEY= the api key given to you in the Application Portal
* BUNGIE_CLIENT_ID= The client ID listed in the Application Portal
* BUNGIE_CLIENT_SECRET= The secret key listed in the Application Portal

Refer [here](https://github.com/Bungie-net/api/wiki/Bungie.net-Application-Portal) for more info about the Application Portal options.

To connect to the mongodb server, this application currently uses the [connect-mongo](https://www.npmjs.com/package/connect-mongo) library. 
By default, session data is encrypted using the following crypto options:
| crypto options | ENV_VAR | default |
| ------------- | ------- | ------- |
| secret | SESSION_STORE_SECRET | No default, this env variable must be user-defined |
| algorithm | ENCRYPTION_ALG | aes-256-gcm |
| hashing | ENCRYPTION_HASH | sha512WithRSAEncryption |
| encodeas | ENCRYPTION_ENCODER | hex |
| key_size | CRYPTO_KEY_SIZE | 32 |
| iv_size | CRYTPO_IV_SIZE | 16 |
| at_size | CRYPTO_AT_SIZE | 16 |        

You may wish to change these for your own production environment. if so, you may change them using the above env variables in your .env file.
refer [here](https://www.npmjs.com/package/connect-mongo#crypto-related-options) for the options available

