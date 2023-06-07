# Requirements
- Java 17
- NodeJS 18

# Recommendation
- MariaDB/MySQL

## Frontend
For the Frontend you will need to host the Svelte application either locally or on a hoster.<br>
We recommend to use Netlify for this, because it allows a quick and easy setup without installing anything!

## Backend
For the Backend we recommend to hide it behind a reverse proxy.<br>
Our recommendation is Cloudflare Tunnels!

# Setup
### Disclaimer
We will be using [Cloudflare Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/install-and-setup/) and Netlify for this setup example.

## Preperation
Before we can start we will need to either download the Frontend part of the Webinterface or just fork the Repo!<br>
We will be forking the Repo in our example.

## Frontend
First we will need to visit the [Netlify page](https://app.netlify.com/).<br>
After creating a new account or login into your already existing account, we will be creating a new site!<br>
Instead of creating a new one and uploading the files we will be setting it up using Github!<br>

For that we will need to go into the dashboard of Netlify and Press on ``Import from Git``.

![image](https://github.com/Ree6-Applications/Webinterface/assets/53257574/1478f946-2547-4d1c-86fe-4e16ee5b9a52)

We will then be asked to connect to a Git Provider, we will be using Github for this.<br>
When selecting Github and, if required, authorized, we will see all our repos.<br>
And we will need to select our fork of the Webinterface repo!

![image](https://github.com/Ree6-Applications/Webinterface/assets/53257574/07031345-347b-41b9-8e42-2fd302a626ef)

Once selected you will see this page.

![image](https://github.com/Ree6-Applications/Webinterface/assets/53257574/6e085c8a-0a65-443f-97ec-f48f4c7ffbd8)

We will need to set ``Frontend/`` as base directory to allow netlify to know where our Frontend is located.

![image](https://github.com/Ree6-Applications/Webinterface/assets/53257574/53a25f4d-332f-4e0e-882e-c1c3e35ea1de)

After entering the right base directory Netlify should automaticly fill the build command.<br>
Now that we finished up the setting up we can deploy it easily!

Once we deployed our application we have the ability to use a custom subdomain!<br>
Please visit [this page](https://www.netlify.com/blog/how-to-bring-a-subdomain-to-netlify-dns/) for more information about this.

## Backend
