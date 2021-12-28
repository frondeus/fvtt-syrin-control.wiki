# Setup: CSV method

> Warning: Currently FoundryVTT **DOES NOT** support uploading CSV files natively
> If you run FoundryVTT locally, you need to place the CSV file manually to desired folder,
> In case of ForgeVTT (hosting) you need to upload it by using AssetsManager as a JPG file and then change file extension back to CSV,
> In case of FoundryServer you can upload CSV by using FTP client

## 1. Get Authentication Token

The authentication token is used to send requests changing the mood or playing the one-shots.
It is mandatory, otherwise plugin wont work!

Go to [Syrinscape Online Control Panel](https://syrinscape.com/online/cp).
On left side of the panel, there is a section "Your token can allow third party services to control your Syrinscape devices".
Click "Copy" button.

![Setup 1](https://user-images.githubusercontent.com/1165825/142780736-70118de0-32bc-4cd7-8d95-055cd44dc054.png)

Next go to Module Settings in Foundry VTT and paste the token in "Auth Token" field.

![Setup 2](https://user-images.githubusercontent.com/1165825/142780756-4e4a23b7-b511-4e22-afbd-8012435e59b1.png)

## 2. Choose CSV file as synchronization method

## 3. Upload CSV file

Go to [Syrinscape Online Master Interface](https://syrinscape.com/online/master/#/).
In top right corner, click hamburger menu and click "Download Remote Control Links (CSV)".

![Setup 3](https://user-images.githubusercontent.com/1165825/142780769-a4a6ea4c-8372-4580-a31e-190578e8f83f.png)

![Setup 4](https://user-images.githubusercontent.com/1165825/142780784-e0513ba6-877c-4a28-8041-72410cb49936.png)

> Warning: This file might weight up to 20-30 MB (depending how many soundsets you have in your library).
> It might be necessary to upload this file to Foundry server using external uploader.

## 4. Select CSV file

Select the File in Module Settings under "Control Links" field.

![Setup 5](https://user-images.githubusercontent.com/1165825/142780804-459a78f3-6947-4172-9a22-e95c373b90a1.png)

![Setup 6](https://user-images.githubusercontent.com/1165825/142780821-523ffa34-4ec0-4ecc-9ea6-c7cef86883b6.png)

Save Changes in Module Settings - SyrinControl will parse the CSV file and hydrate its library with new moods, soundsets and elements.
Now you are ready to play some music!
