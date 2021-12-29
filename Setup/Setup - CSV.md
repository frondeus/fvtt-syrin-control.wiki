## 1. Get Authentication Token

The authentication token is used to send requests changing the mood or playing the one-shots.
It is mandatory, otherwise plugin wont work!

Go to [Syrinscape Online Control Panel](https://syrinscape.com/online/cp).
On left side of the panel, there is a section "Your token can allow third party services to control your Syrinscape devices".
Click "Copy" button.

![Setup 1](https://user-images.githubusercontent.com/1165825/142780736-70118de0-32bc-4cd7-8d95-055cd44dc054.png)

Next go to Module Settings in Foundry VTT and paste the token in "Auth Token" field.

![Setup 2](https://github.com/frondeus/fvtt-syrin-control/raw/master/docs/setup/setup_auth_token.png)

## 2. Choose CSV file as synchronization method

## 3. Select CSV file

Go to [Syrinscape Online Master Interface](https://syrinscape.com/online/master/#/).
In top right corner, click hamburger menu and click "Download Remote Control Links (CSV)".

![Setup 3](https://user-images.githubusercontent.com/1165825/142780769-a4a6ea4c-8372-4580-a31e-190578e8f83f.png)

![Setup 4](https://user-images.githubusercontent.com/1165825/142780784-e0513ba6-877c-4a28-8041-72410cb49936.png)

> Warning: This file might weight up to 20-30 MB (depending how many soundsets you have in your library).

Select the File in Module Settings under "Control Links" field.

![Setup 4](https://github.com/frondeus/fvtt-syrin-control/raw/master/docs/setup/upload_file.png)

SyrinControl will parse the CSV file and hydrate its library with new moods, soundsets and elements.
Now you are ready to play some music!

![Setup 5](https://github.com/frondeus/fvtt-syrin-control/raw/master/docs/setup/file_uploaded.png)
