# What is Connect
[Connect](https://connect.magica-us.com/) is a tool for backing up your Magia Record account data.

**Post EoS Update: Because it is unknown whether Connect can still work post EoS, it is now closed to avoid the risk of people getting banned trying to use it.**

# Why use Connect
There are two uses:
- In the event a private server is created, we plan to allow people to use their saved data to upload their account.
    - A snapshot is not required to use the private server. This is for if you want to continue with the same account.
- We also plan to make a web viewer. It will let you view the details of your account with the zip file.

We recommend using Connect sooner rather than later, because some people run into issues using it or transferring your account back after (e.g. country code issues), and you will no longer be able to download your data after End of Service. You can always create a second, more up to date, backup later

# Basic instructions
Press the pink question mark at the top for basic instructions.

![connect help](https://github.com/user-attachments/assets/56ba1e50-b49b-478b-8e97-1e64153e1958)

# Before you begin

If you use Connect with your Transfer ID and password, it will log you out of your app. You want to log back in after so you can get the official archive app and Exedra transfer code. If you don't have access to your Magia Record device, you might want to hold off on using Connect, or be willing to transfer you account into an emulator after.

A few people reported being unable to transfer their account back because of country code errors, although one of them was able to transfer into Rayshift. It is unclear why this is happening or if it's related to Connect, but the vast majority of people were able to transfer back. If you want to avoid the risk completely, use the `C5XyOsaM.json` method instead of transfer ID and password because it does not log you out.

# How to use Connect
Connect can be used on both mobile and PC. Due to the wide variety of different platforms and browsers, not all the methods may work for you. Please try all that you can until you find something that works.

## Step 1: Set up Connect
The first step is to prepare Connect. This involves either loading the CORSless UI or unblocking CORS. Only one method needs to work before you can continue to step 2. If a method doesn't work, try a different one.

### PC

#### Method 1: CORSless with console
1. Go to https://android.magi-reco.com/magica/index.html
2. Open the console.
    - Chrome: Press ctrl + shift + j on Windows/Linux or cmd + option + j on MacOS
    - Firefox: Press ctrl + shift + k on Windows/Linux of cmd + option + k on MacOS
    - If they don't work or you have a different browser, please google how to open the console on your browser.
3. Copy `import('https://connect.magica-us.com/law-of-cycles');` into the console and press enter.
    - You should see the following (example in Firefox):

    ![Import command in console](https://github.com/user-attachments/assets/8ad9e49f-d0de-4014-b489-c3202fd7bba7)
4. If it was successful, the address bar should say you are still on https://android.magi-reco.com/magica/index.html but now you see the Connect UI

![Connect main screen](https://github.com/user-attachments/assets/81554aaa-eb99-4eae-9c9c-51d4bef8fd4b)

#### Method 2: CORSless with address bar
1. Go to https://android.magi-reco.com/magica/index.html
2. Copy `javascript:import('https://connect.magica-us.com/law-of-cycles');` into the address bar
    - Check if the `javascript:` at the beginning was removed. Most browsers strip it when you try to copy and paste in JavaScript code as a security measure.
    - Make sure to replace the existing URL so it's just the JavaScript string.
3. Press enter.
4. If successful, you should see the Connect UI. A screenshot of it is in method 1.

#### Method 3: CORS unblocker
1. Download a CORS unblocker extension
    - Firefox: https://addons.mozilla.org/en-US/firefox/addon/cors-unblock/
    - Chrome: https://chromewebstore.google.com/detail/cross-domain-cors/mjhpgnbimicffchbodmgfnemoghjakai
    - Other browsers likely have their own extension.
2. Ensure that the extension is active.
    - On Firefox, I found the extension is disabled by default and needs to be enabled by clicking it.
        - Disabled: ![image](https://github.com/user-attachments/assets/527d8352-19d5-4ab4-8b90-49709c6db6aa)
        - Enabled: ![image](https://github.com/user-attachments/assets/71f6201d-3b66-4b48-b6bb-2106d99b7baf)
3. Connect is now setup.
    - Remember to uninstall the extension when you're done because having CORS unblocked is a major security weakness that a malicious website can take advantage of.

### Mobile

#### Method 4: CORSless with address bar
This method has only been reported to work with Chrome on Android, although you are free to try other browsers and devices.

1. Open Chrome on Android
2. Go to https://android.magi-reco.com/magica/index.html
3. Copy `javascript:import('https://connect.magica-us.com/law-of-cycles');` into the address bar
    - Check if the `javascript:` at the beginning was removed. Most browsers strip it when you try to copy and paste in JavaScript code as a security measure.
    - Make sure to replace the existing URL so it's just the JavaScript string.
4. Press enter.
5. If successful, you should see the Connect UI. A screenshot of it is in method 1.

#### Method 5: CORS unblocker
For simplicity, space, and reduction in research time. Only a method for install a CORS unblocker for Firefox on Android will be described. You may conduct your own research for other browsers and devices.

1. Open Firefox on Android.
2. Go to https://addons.mozilla.org/en-US/firefox/addon/cors-unblock/
3. Switch to desktop mode.
    - Instructions on how to do so: https://support.mozilla.org/en-US/kb/how-do-i-change-desktop-view-firefox-android
4. Click "Add to Firefox"
    - Warning: after installing, you will be redirected to the developer's website, where there may be fake download button ads. Do not click on them.
5. CORS needs to be first enabled, as the extension disables it by default, in order to do so: tap the hamburger menu in the browser > Extensions and enable CORS by tapping the extension's icon
    - Disabled: ![35941](https://github.com/user-attachments/assets/a0e88d15-7bae-4810-90fb-eb9338967916)
    - Enabled: ![359474](https://github.com/user-attachments/assets/abdac2dd-3806-431a-ad52-06df72d4d2b7)
6. Return to https://connect.magica-us.com/. Connect is now set up.
    - Remember to go to the extension manager and uninstall the extension when you're done because having CORS unblocked is a major security weakness that a malicious website can take advantage of.

## Step 2: Downloading the account data
This is mostly the same for PC and mobile. Only one method needs to work. If one doesn't work, try another one

#### Method 1: Transfer ID and password
Note: this method logs you out of you device.

1. Country code rules apply, so if necessary, use a VPN.
    - Country code rules are described here https://magireco.fandom.com/wiki/Account_Transfer#Country_Code_Mismatches
    - TunnelBear has a known issue, but can still be used. Other VPNs may have problems too. Check the troubleshooting guide if you have problems.
2. Enter your transfer ID and password.
3. Punch the cute pink button.
4. Collecting data may take 5 or more minutes, depending on your network and computer speed. Wait for it to finish.
5. If a zip file is downloaded, you have successfully saved your data.
6. Log back into your device. Make sure to follow country code rules.
    - It is important to do this before EoS so you have access to the archive app and Exedra transfer code.
    - This won't apply to most of you, but if you are helping the Magia Union Translation collect data with the proxy/archive app, you need to follow the archive app tutorial to log back in, just like when you logged in the first time. Make sure to upgrade to rayshift_debug before opening the app.

#### Method 2: Use `C5XyOsaM.json`
`C5XyOsaM.json` Is a credential file for your account. You won't need to use your transfer ID and password.

The advantage of this method is that you don't have to worry about country code issues and you won't get logged out of your account. However, root is required.

1. Root you Android device.
2. Get your `C5XyOsaM.json`
    - On the official app, it can be found at `/data/data/com.aniplex.magireco/files/madomagi/C5XyOsaM.json`
    - On Rayshift, it can be found at `/data/data/io.kamihama.magiatranslate/files/madomagi/C5XyOsaM.json`
3. Upload `C5XyOsaM.json` to Connect
4. Punch the cute pink button.
5. If a zip file is downloaded, you have successfully saved your data.

### Troubleshooting

#### Error 1: You get an error telling you that there was an error while parsing a JSON or that it unexpectedly received HTML while using a VPN.
Example of SyntaxError:

![Connect SyntaxError](https://github.com/user-attachments/assets/ef4ccec7-578f-4691-859e-0b323d3ad0ff)

A known issue with TunnelBear is that sometimes the game server will respond with an HTML page telling it to upgrade to a new version instead of JSON. Other VPNs may also experience this, but we have no evidence yet. Fortunately, only some servers are reconnected. To fix this simply disconnect and reconnect, or switch to a different country and back, to switch servers (disconnecting and immediately reconnecting does not switch servers). You can check your IP address with a website to verify that you're on a different server. Every time you switch servers, try Connect again. Keep doing this until it works.

Alternatively, you can try a different VPN app, such as the free version of ProtonVPN.

#### Error 2: You get a NetworkError but the zip file is still downloaded

Example of NetworkError:

![Connect NetworkError](https://github.com/user-attachments/assets/f349300f-469f-4376-84ab-5f4f71e10c25)

It is not known why this happens, but you should be able to download your account data without any errors. If you see any error, but your zip file was still downloaded, I recommend trying again until it downloads with no error, just to be on the safe side.

#### Likely Occurance: Some data is skipped

![Connect skipped data](https://github.com/user-attachments/assets/f3270519-1c84-4df5-a3e8-af64574345d9)

Some data are only be present under specific circumstances and will be skipped otherwise. This is normal and not a problem.

#### Country code issues while transferring back

* If you have country code issues, first read carefully [this guide](https://magireco.fandom.com/wiki/Account_Transfer#Country_Code_Mismatches) and follow it's instructions. Notably, you need to reset the country code after getting a country code error.
* Try using a different proxy or VPN (e.g. ProtonVPN).
* Try using the same device you used Connect on. If you were able to use Connect with the transfer ID and password, you must have gotten past the country code requirement.
* Try using [Rayshift](https://www.tumblr.com/muffinrecord/652534933645115392/the-rayshift-patch-guide). One person reported being able to transfer into Rayshift without a VPN, despite having country code issues with the official app.

#### Other issues
If you have other issues, you can visit the [Magia Union Translation Discord](https://discord.gg/magia-union-translations) for help. If you share screenshots, make sure to not include your transfer credentials in them.

## What's next?

- Once you have your zip file, congratulations! your data is now safe. Take care not to lose your file as we are not storing it for you.
- The zip file is a snapshot of your account, so if you advance your account (e.g. get a new magical girl), you'll need to create a new backup to save it.
- If you used the transfer ID and password, remember to transfer back into the app before EoS so you will have the archive app and Exedra transfer code.
    - Some people found that after transferring back, the app starts verifying data integrity and it can take a long time to finish. The progress will say "-/-" and the bar won't move. If you see that, just wait for it to complete. It's not a cause for concern unless it takes a super long time.
- If you installed a CORS unblocker, make sure to uninstall it to avoid leaving a security weakness in your browser.
- If you want to backup multiple accounts (not due to NetworkErrors in random places) or backup the same account multiple times, it's highly recommended to reload the page between backups.