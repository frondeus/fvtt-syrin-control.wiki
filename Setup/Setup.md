# How to setup

Since v0.3.0 there is no need for advanced setup. It means, you do not have to setup CORS proxy or download CSV.
This plugins is going to "just work" :) 

## How to get Authentication Token

The authentication token is used to send requests changing the mood or playing the one-shots.
It is mandatory, otherwise plugin wont work!

Go to [Syrinscape Online Control Panel](https://syrinscape.com/online/cp).
On left side of the panel, there is a section "Your token can allow third party services to control your Syrinscape devices".
Click "Copy" button.

![Setup 1](https://user-images.githubusercontent.com/1165825/142780736-70118de0-32bc-4cd7-8d95-055cd44dc054.png)

Next go to Module Settings in Foundry VTT and paste the token in "Auth Token" field.

![Setup 2](https://github.com/frondeus/fvtt-syrin-control/raw/master/docs/setup/setup_auth_token2.png)