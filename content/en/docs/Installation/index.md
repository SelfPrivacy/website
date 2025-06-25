---
title: "Install"
linkTitle: "Install"
weight: 3
description: >
  A step by step guide for setting everything up
---

<!-- разные гайды для разных платформ? -->

<!-- !!!  процесс установки в аппке со скринами -->
## Open the Application

It should start with the first step of setup wizard.

![alt text](01-image.png)

If you've already opened an app and decided to setup later, you'll need to enter the setup wizard again.

![alt text](02-image.png)

## Pick the server provider you've registered with

![alt text](03-image.png)

## Use the hosting provider API token you've obtained earlier

![alt text](04-image.png)

## Choose the server location and specifications

![alt text](05-image.png)

- Select a server closer to your current location.
- If you have around 5 users, a server with minimal specifications will be sufficient.

## Pick a server

<!-- как снимаются деньги? -->
![alt text](06-image.png)

## Pick the DNS provider you've registered with

![alt text](07-image.png)

## Enter the DNS provider API token

![alt text](08-image.png)

## Enter the keyID and Master Application key for Backblaze

![alt text](09-image.png)

## The app should detect the domain name automatically

![alt text](10-image.png)

## Create a master account that will act as the administrator.
- Save the account password in a password manager.

![alt text](11-image.png)

## At the end, click "Create Server".

![alt text](12-image.png)

## It will run a set of checks

This step might take a long time.
<!-- почему долго -->

You can quit the app now
<!-- можно выйти из приложения и вернуться потом, процесс будет идти -->

1. DNS setup
2. ????
3. ????
4. TLS sertficates

![alt text](13-image.png)

If something goes wrong, contact the [support chats]({{< relref "/docs/FAQ/_index.md#how-to-get-help" >}}).

## Create a server recovery key

If something happens to your device, with the recovery key, you can seamlessly connect to the old server.

1. Open the app
2. Go to the "More" menu, then "Recovery Key"
3. Click "Generate Key"

You will see a list of words — this will be your key. Save it in a password manager.
For security reasons, the application does not allow copying the key.

**Don't loose this key. It gives an attacker full access to your server.**

🎉 Congratulations! You are now ready to use private services.