## 1. Get Authentication Token

The authentication token is used to send requests changing the mood or playing the one-shots.
It is mandatory, otherwise plugin wont work!

Go to [Syrinscape Online Control Panel](https://syrinscape.com/online/cp).
On left side of the panel, there is a section "Your token can allow third party services to control your Syrinscape devices".
Click "Copy" button.

![Setup 1](https://user-images.githubusercontent.com/1165825/142780736-70118de0-32bc-4cd7-8d95-055cd44dc054.png)

Next go to Module Settings in Foundry VTT and paste the token in "Auth Token" field.

![Setup 2](https://user-images.githubusercontent.com/1165825/142780756-4e4a23b7-b511-4e22-afbd-8012435e59b1.png)

## 2. Choose Online API as synchronization method

> Warning: While this method is somehow superior (does not require uploading CSV files, your Foundry is up-to-date with Syrinscape all the time), currently it has some technical limitations, and requires extra CORS proxy.
> With Foundry Team and Syrinscape Devs we are currently working on solving those limitations to provide easy-to-use solution for all GMs.
>
> Nevertheless, if you are determined enough, here are tips how to enable it now :)

Currently Syrinscape Online API denies access with CORS (Cross-Origin Resource Sharing) enabled.
It means, while Foundry game can send "Fire and Forget" kinds of requests to Syrinscape (requests where we do not wait for the response, for example "Set Mood", or "Play Element"), it cannot send request to retrieve all soundsets in GM library.

However, this is only the limitation of the browser, not the server. It means, you can setup a CORS proxy server that would redirect traffic to Syrinscape Online API and set correct CORS header allowing Foundry to listen on responses.

[CORS anywhere](https://github.com/Rob--W/cors-anywhere) seems to be a fine solution.

Because SyrinControl needs only GM access and runs in browser, it means, you do not need pay for extra hosting.
You can run this server **on localhost**.

> If you run FoundryVTT under HTTPS connection (for example by using ForgeVTT hosting), you **need to hide the CORS proxy under HTTPS proxy or setup the CORS with HTTPS certs**. This HTTPS certificate, however can be self-signed.

```javascript
var host = process.env.HOST || '0.0.0.0';
var port = process.env.PORT || 8080;

var cors_proxy = require('cors-anywhere');

cors_proxy
	.createServer({
		originWhitelist: [], // Allow all origins
		requireHeader: ['origin', 'x-requested-with'],
		removeHeaders: ['cookie', 'cookie2']
	})
	.listen(port, host, function () {
		console.log('Running CORS Anywhere on ' + host + ':' + port);
	});
```

Now, with CORS (+ HTTPS nginx) running, go to Module Settings and modify "Syrinscape API address".
Prepend it with `http://localhost:8000/` or `https://localhost:8443`. Exact value depends on your setup.

![Setup 7](https://user-images.githubusercontent.com/1165825/142780850-bbbf2948-f512-40e0-b5fb-e7942a1748c6.png)

Thats it! No CSV, no hassle.

## Docker-compose example

Note: If you have experience with `docker` and `docker-compose`, you can look at `docs/cors/docker-compose.yml`.
I prepared NGINX proxy and CORS proxy with self-signed certificate.

Just go to directory and run `docker-compose up`.
In Syrinscape API address you can set: `https://localhost:8443/cors/https://syrinscape.com/online/frontend-api/` and enjoy the music.
