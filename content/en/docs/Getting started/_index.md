---
title: "Getting Started"
linkTitle: "Getting Started"
weight: 1
description: >
  A step by step guide for setting everything up
aliases:
- /en/second
---

## How it works
Self-hosting is "independent server hosting" or "hosting yourself". This is when you install free alternatives on your own or rented servers (VPS) instead of using something like Google. This software is often more functional, private and secure.

Self-hosting can be troublesome even for experienced users.

The SelfPrivacy application is, roughly speaking, a set of instructions that change something in the server.
<!-- сюда бы инфографику -->
SelfPrivacy consists of two parts:
- [a backend daemon running on your server](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api)
- [app interface](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app)

SelfPrivacy tries to simplify self-hosting by automating some steps:

- Setting up a domain for the applications

  Once you have configured your domain and copied the API key into the SelfPrivacy application — your domain is managed completely automatically:

  - Records are created for all services;
  - Updated if necessary;

- Configuring a TLS certificate;

  Security of communication with your server is ensured by TLS ≥ v.1.2, like in banks. For this purpose SelfPrivacy uses a certificate from [Let's Encrypt](https://letsencrypt.org/), the world's most popular provider trusted by millions of web portals.

- Not missing critical security updates;

  A once-configured server is not completely secure. Over time, bugs may appear in the services, and the server becomes susceptible to hacking. Unfortunately, this is not such a rare occurrence. That's why responsible IT professionals regularly update their servers. SelfPrivacy does it for you.

  - System updates;
  - Major NixOS releases;

  SelfPrivacy server daemon also needs to be updated when we add new functionality or fix bugs. Updating often happens automatically, but sometimes you have to manually confirm a system configuration update to make the new features work.

  Application installed from the repository (such as F-Droid or Google Play) updates automatically.

- Making regular backups;

  Backups allow you to both repair broken servers and migrate from one server to another. All backups are encrypted, under the hood we use Restic. Each service's data is backed up individually.

  Backups can also be done automatically at user-defined intervals.

- Making sure there is enough free disk space and other resources;

  The application keeps track of the free space on the server disks and allows you to transfer data between them. If the partition is expandable, the app can automatically order more space after user confirmation.

  When there are a lot of users or services, the server can start to slow down.

  Through the application you can monitor the current resource consumption, and soon it will be possible to order an upgrade of the virtual machine.

- Managing service users;

  Each service has its own administrator interface that allows you to manage users. However, we are working to integrate this functionality into the application and automatically create users from a common list.

Console access via SSH is needed only in exceptional cases:

- Fixing upgrade errors or unexpected bugs,
- Server tuning for experienced NixOS users.

For security reasons, access to SelfPrivacy server administration via SSH is disabled by default. It's usually not needed.

We are working to ensure that the general configuration of SelfPrivacy can be extended with your own Nix files, which will not interfere with automatic updates.

## The system is very complex, why is it private?
- All transactions take place between your application, your server, and your service providers without SelfPrivacy being involved.
- Your copy of SelfPrivacy App is completely autonomous and independent in managing your infrastructure. No information about your interactions with your infrastructure reaches SelfPrivacy.
- All backups of your services leave your server in a fully encrypted form. You can read more about this in our [privacy policy]({{< ref "/privacy-policy/" >}}).

## Before you start:

### Find a card with money

The app itself is free, but hosting and domain name registrars are not.
<!-- зачем деньги? почему карточка? а криптой можно? сколько стоит? почему нельзя бесплатный домен? -->

### Find your passport

The hosting provider may ask for proof of identity when you sign up.

In addition, the European jurisdiction requires to [know your customer](https://en.wikipedia.org/wiki/Know_your_customer).

Providing photos or photocopies of documents to anyone online is a bad practice that we condemn. We are looking for solutions to this problem.

<!-- зачем паспорт? почему то что тут просят паспорт это ок? приложение ничего не знает про паспорт -->

### Prepare a password manager
You will register many different accounts, each with unique and complex password. `Qwerty123` or `VerySecurePassw0rd` are very bad passwords. A good password is a passphrase: `expert repose postwar anytime glimpse freestyle liability effects` or strings like `}Rj;EtG:,M!bc4/|`.

SelfPrivacy uses API tokens to manage services in accounts like you would. _API tokens_ are almost the same as login and password, only for a program, not a person.

<!-- как выглядит апи токен? -->

We will generate 3 tokens:
- Hosting provider token
- DNS provider token
- Backup provider token

We will also create a server recovery key token after installation.

It's too much to remember.

It's better to store passwords and API tokens in a password manager. This way, you have to remember only the password manager's password.

#### How to pick a password manager
- [KeePassXC](https://keepassxc.org/download/)

### Choose a domain name

<!-- как выбрать? надо чтобы хорошо на почтовом адресе смотрелось? из чего состоит домен? все доменые зоны ок? -->

The potential for creativity is enormous, you're allowed up to 63 characters + several hundred variations of domain extension such as `.com`, `.org`, `.icu`, etc. You could opt for something simple like your surname, such as `smith.live` or `doe.health`, or go for something more creative like `oops-happens.shop`.

Choose a name that's easy to dictate over the phone and to put on a business card.

<!-- ссылку -->

### Pick the service providers
**We do not get paid by any service providers!** We are not affiliated with them in any way. We chose them purely for professional reasons. But we do not exclude partnership in the future.

<!-- как выбрать провайдера? из каких можно выбрать? -->
> Can I trust my hosting provider?

We have all experienced being disconnected from the Internet due to overdue payments, or having our home power cut off due to technical problems somewhere in the house or city. Therefore, in order to provide a stable online service, they turn to hosting providers - special companies that provide computer facilities for rent and undertake to do everything possible for their stable operation: backup power supply schemes of equipment in case of emergency, backup highways to connect to the Internet, as well as protection against earthquakes, fires and floods according to the latest science and technology.

A reasonable question: can you trust these services, since all the data stored on your leased server is, after all, the data stored on the disc provider's discs.

There is no clear answer to this question, because at the request of law enforcement agencies from the provider's jurisdiction, your data will surely be handed over without too many questions. But... do you often have problems with the foreign law?

### Hosting provider

### Hosting
Currently we only support [Hetzner](https://www.hetzner.com/) and [Digital Ocean](https://www.digitalocean.com/).

Reasons we chose them:
- low price,
- acceptable level of service,
- quality REST API.

We're looking forward to support other options:
- Personal home server
- [OVH](https://www.ovhcloud.com/)
- [Scaleway](https://www.scaleway.com/)

[Suggest another hosting provider](https://forum.selfprivacy.org/c/feature-requests/provider-suggestions/6)
<!-- https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/574 -->
<!-- какая ссылка лучше? -->


#### Domain name provider
- [CloudFlare: How to choose the best domain name registrar](https://www.cloudflare.com/learning/dns/glossary/choose-the-best-domain-name-registrar/)

You can choose any domain registrar you like to purchase your personal address on the Internet — the domain. It's a text string that will point to the server.
* **Сheck the annual renewal price,** it can significantly exceed the initial purchase cost.
* **A normal domain price is $8-10 per year.**

- [Compare Prices of All Top-Level Domains](https://tld-list.com/)

| Registrar                                   | Jurisdiction                                              | WHOIS Proxy\*                     | Starting Price\*\* | About Data Collection                                                                                                                                                                                                             |
| ------------------------------------------- | --------------------------------------------------------- | --------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Njalla](https://njal.la/)                  | 🇨🇷 Costa Rica entity (operated from 🇸🇪 Sweden / 🇰🇳 Nevis) | [**Yes**](https://njal.la/about/) | **$15-30**         | Collects only an e-mail + payment TX-ID. [TOS](https://njal.la/tos/)                                                                                                                                                              |
| [OrangeWebsite](https://orangewebsite.com/) | 🇮🇸 Iceland                                                | **No**                            | **$15**            | “We collect the **minimum amount of information**” and disclose only on Icelandic-court order. [Privacy Policy](https://orangewebsite.com/docs/privacy-policy.php)                                                                |
| [Porkbun](https://porkbun.com/)             | 🇺🇸 USA                                                    | **No**                            | **$1**             | Collects standard [ICANN](https://www.icann.org/resources/pages/welcome-2012-02-25-en) set + anti-fraud logs; **“we do _not_ sell or trade personal data”**. [Privacy Policy](https://porkbun.com/legal/agreement/privacy_policy) |
| [Epik](https://epik.com/)                   | 🇺🇸 USA                                                    | **No**                            | **$10-15**         | States limited collection. [Privacy Policy](https://www.epik.com/privacy/). In 2021 breach leaked 180 GB of customer data [Breach report](https://en.wikipedia.org/wiki/2021_Epik_data_breach)


#### DNS provider

Сhoose from:
- [deSEC](https://desec.io/)
- [DigitalOcean DNS](https://docs.digitalocean.com/products/networking/dns/)
- [CloudFlare](https://cloudflare.com)

[deSEC](https://desec.io/) is a more private option and is recommended by default.

[Cloudflare](https://cloudflare.com) likely collects data in proxy traffic mode, otherwise it's hard to explain why they would offer such services for free. **We don't proxy anything and use it only as a DNS server.**

#### Backup provider
Currently, we only support [Backblaze](https://www.backblaze.com/) for storing encrypted backups.

- The first 20GB are free and significantly cheaper than AWS.
- [Backblaze](https://www.backblaze.com/) publishes its hardware developments in open source.
- [Backblaze shares statistics on disk failures](https://www.backblaze.com/b2/hard-drive-test-data.html), which can help you choose the most reliable and tested option.
- Backblaze only sees the IP address of your server, not the device with the application.

In the future, we might replace Backblaze with a self-hosted solution or a peer-to-peer one.
<!-- сюда бы ссылку на беклог или ишуй или форум -->

### Install the app
Make sure it's the latest version.

## Register needed accounts

We don't want to trust all data to one company, so we'd rather distribute parts of the system to different places. That's why we use different providers for everything.

Sometimes account activation can take up to several days or require additional documents. Use real documents and fill everything out carefully.

### Domain provider

Visit your domain registrar. As an example, we will use [Porkbun](https://porkbun.com).

**When registering a domain, you must provide a real email and phone number, otherwise, your registration could be revoked.** If you can't renew the domain, the system will not function as intended.

**Be sure to enable additional account protection — the second factor (MFA, 2FA).**
Without this simple step, your data will not be safe.

 ### DNS provider

#### Connecting Domain to DNS Server
{{< tabpane text=true >}}
  {{% tab "deSEC" %}}

### If you chose deSEC: How to add a domain

1. [Log in to your account](https://desec.io/domains).

2. Click on the **plus** button.
{{< imgproc dns_add_domain Fill "626x287" />}}

3. Enter your domain name. Click **Save**.

4. Copy the names obtained in the **Nameservers** field.
{{< imgproc dns_add_domain2 Fill "626x287" />}}

For the example domain cat-meowmeow.corp, we obtained the nameservers: **ns1.desec.io** and **ns2.desec.org**. The nameservers you receive might be different.

{{% /tab %}}
  {{% tab "Cloudflare" %}}

### How to add a domain on Cloudflare

1. Go to [this link](https://dash.cloudflare.com) and log in to your account.

2. On the left menu, click **Websites**, then the blue **Get started** button.
{{< imgproc dns_add_domain_cloudflare Fill "626x287" />}}

3. Select the **Free** plan and click **Continue**.
{{< imgproc dns_add_domain_cloudflare2 Fill "626x287" />}}

4. On the **Review DNS records** tab, don't change anything. Click **Continue**.
{{< imgproc dns_add_domain_cloudflare3 Fill "626x287" />}}

5. In step 3, copy the **nameservers**. Then click **Continue**.
{{< imgproc dns_add_domain_cloudflare4 Fill "626x287" />}}

6. On the final page, click **Finish later**.
{{< imgproc dns_add_domain_cloudflare5 Fill "626x287" />}}

Just now we selected the free plan and obtained the nameservers: **alberto.ns.cloudflare.com** and **michelle.ns.cloudflare.com**. The nameservers you receive might be different.

{{% /tab %}}
  {{% tab "DigitalOcean DNS " %}}

### How to add a domain on DigitalOcean DNS

If you plan to use DigitalOcean for both the server and DNS (which we do not recommend), you **will need to create a separate project (in the DigitalOcean interface) for DNS records**.

DigitalOcean provides only tokens that give full access to everything in the project.
The token for the server remains on your device, but the token for DNS records will be sent to your new server.
If the DNS token has access to the server itself, in the event of a breach, the attacker could destroy the server.

1. Create a new project, then go to manage the new project.

2. Click the **Create** button at the top, and select **Domain/DNS**.
{{< imgproc docean_create_domain Fill "626x287" />}}

3. Enter your domain name and select the project created for domain management.
{{< imgproc docean_project Fill "626x287" />}}

4. Click **Add Domain**.

You will get the nameservers, which will be needed in the next step.

{{% /tab %}}
{{< /tabpane >}}

## Use the obtained nameservers with your registrar

DigitalOcean has a good guide for many popular registrars. Even if you have picked another DNS provider, this guide can help you:
- [Point to DigitalOcean Name Servers From Common Domain Registrars](https://docs.digitalocean.com/products/networking/dns/getting-started/dns-registrars/#instructions)

Here are the instructions for [Porkbun](https://porkbun.com), but the steps should be roughly similar for any domain registar.

1. Go to the domain management panel.
{{< imgproc porkbun Fill "626x287" />}}

2. Hover over the purchased domain and click **DNS**.
{{< imgproc porkbun2 Fill "626x287" />}}

3. In the domain management panel, find the **Authoritative nameservers** setting.
{{< imgproc porkbun3 Fill "626x287" />}}

4. Click **Edit**.

5. Enter the nameservers obtained in the previous step.

Within a few minutes or, in the worst case, up to two days, the settings will take effect.

{{< tabpane text=true >}}
  {{% tab "deSEC" %}}

### If you have chosen deSEC: How to get a token

1. Log in [here](https://desec.io/login).

2. Go to the [Domains page](https://desec.io/domains).

3. Go to the **Token management** tab.

4. Click on the round "plus" button in the upper right corner.
{{< imgproc desec-tokenmanagment Fill "626x287" />}}

5. "**Generate New Token**" dialogue must be displayed. Enter any **Token name** you wish. Advanced settings are not required, so do not touch anything there.

6. Click on **Save**.

7. Make sure you save the token's "**secret value**" as it will only be displayed once.
{{< imgproc dncsec-copy Fill "626x287" />}}

8. Now you can safely **close** the dialogue.

{{% /tab %}}
  {{% tab "Cloudflare" %}}

### How to get a token on Cloudflare

{{< video src="Cloudflare" muted="true" autoplay="true" autoplay="true" loop="true" >}}

1. Visit the following [link](https://dash.cloudflare.com/) and log in to the account you created earlier.

2. Click on the profile icon in the upper right corner (for the mobile version of the site:
click on the **menu** button with three horizontal bars in the upper left corner).
From the menu that appears, click **My Profile**.
{{< imgproc cloudflare-my-profile Fill "626x287" />}}

3. We have four configuration categories to choose from: **Preferences**, **Authentication**,
**API Tokens** and **Sessions**. Select **API Tokens**.

4. The first item we see is the **Create Token** button. Click it.

5. Scroll down until you see the **Create Custom Token** field and the **Get Started** button on the right side.
Press it.

6. In the **Token Name** field, give your token a name. You can create your own name and treat it like a pet name :)

7. Next, we have **Permissions**. In the first field, choose **Zone**.
In the second field, in the middle, select **DNS**. In the last field, select **Edit**.

8. Click on the blue label at the bottom **+ Add more** (just below the left field that we filled in earlier).
Voila, we have new fields. Let's fill them in the same way as in the previous section, in the first field
we choose **Zone**, in the second one also **Zone**. And in the third one we press **Read**. Let's check what we have:

{{< imgproc cloudflare-permissions Fill "628x203" />}}
Your selection must look like this.

9. Next, look at **Zone Resources**. Below this heading there is a line with two fields.
The first should be **Include**, and the second should be **Specific Zone**.
Once you select **Specific Zone**, another field will appear on the right. Here you select our domain.

10. Scroll to the bottom and click the blue button **Continue to Summary**.

11. Check that you have selected everything correctly. You should see a line like this:
your.domain - **DNS:Edit, Zone:Read**.

12. Press **Create Token**.

13. Copy the created token.

{{% /tab %}}
  {{% tab "DigitalOcean DNS" %}}

### How to get a token on DigitalOcean DNS

The instructions for obtaining a token for DigitalOcean DNS are similar to those used for DigitalOcean hosting servers. However, for managing DNS, you need to create a separate project. Be careful in the project selection menu to avoid confusion. Tokens from different projects should not be the same.

{{< video src="do" muted="true" autoplay="true" loop="true" >}}

1. [Log in to the previously created account](https://cloud.digitalocean.com/projects).

2. In the left menu, go to the **API** page - the last item at the very bottom.

3. Click **Generate New Token** in the **Personal Access Tokens** menu.

4. Set **Expiration** to **No expire**.

5. Set **Scopes** to **Full Access**.

6. Click **Generate Token**.

7. **Copy the token**.

{{% /tab %}}

{{< /tabpane >}}

 ### Hosting provider
 ### How to get server provider token

{{< tabpane text=true >}}
  {{% tab "Hetzner" %}}

### Hetzner

1. [Log in into account you created earlier](https://console.hetzner.cloud/).

2. Open the project you created. If none exists, create one.

3. _Point the mouse at the side panel._ It should open and show you menu items. We are interested in the last one — **Security** (with a key icon).
{{< imgproc hetzner Fill "626x287" />}}

4. Next, at the top of the interface we see something like the following list:
**SSH Keys, API Tokens, Certificates, Members.**
We need the **API Tokens**. Click on it.

5. On the right side of the interface you will see the **Generate API token** button. Press it.
{{< imgproc hetzner2 Fill "626x287" />}}

6. In the **Description** field, give your token a name (this can be any name that you like, it does not change anything in essence).

7. Under **Description**, select **permissions**. Select **Read & Write**.

8. Click **Generate API Token.**

9. A window with your token will appear, save it.
{{< imgproc hetzner3 Fill "626x287" />}}

{{% /tab %}}

  {{% tab "DigitalOcean" %}}

### DigitalOcean

{{< video src="do" muted="true" autoplay="true" loop="true" >}}

1. [Log in to the previously created account](https://cloud.digitalocean.com/account/).

2. In the left menu, go to the **API** page - the last item at the very bottom.

3. Click **Generate New Token** in the **Personal Access Tokens** menu.

4. **Copy** the token.

{{% /tab %}}

{{< /tabpane >}}


### Backup provider
#### How to get Backblaze token

{{< video src="Backblaze" muted="true" autoplay="true" autoplay="true" loop="true" >}}

1. [Log in to the previously created account](https://secure.backblaze.com/user_overview.htm).

2. On the left side of the interface, select **App Keys** in the **B2 Cloud Storage** subcategory.

3. Click on the blue **Generate New Master Application Key** button.

4. In the appeared pop-up window confirm the generation.

5. Copy **keyID** and **applicationKey**.

## Installation
<!-- !!!  процесс установки в аппке со скринами -->

Open the Application

Enter the setup wizard. It's time to use the tokens we obtained earlier.

The application will prompt you to choose the server location and specifications. We recommend selecting a server closer to your current location.
If you have around 5 users, a server with minimal specifications will be sufficient.

The application will prompt you to create a master account that will act as the administrator. Save the account password in a password manager.

At the end, click "Create Server".

<!-- можно пойти погулять -->
<!-- можно выйти из приложения и вернуться потом, процесс будет идти -->

<!-- CTA -->
If something goes wrong, contact the [support chats]({{< relref "/docs/FAQ/_index.md#how-to-get-help" >}}).


### Create a server recovery key

If something happens to your device, with the recovery key, you can seamlessly connect to the old server.

1. Open the app
2. Go to the "More" menu, then "Recovery Key"
3. Click "Generate Key".

You will see a list of words — this will be your key. Save it in a password manager.
For security reasons, the application does not allow copying the key.

**Don't loose this key. It gives an attacker full access to your server.**

🎉 Congratulations! You are now ready to use private services.

## Connecting to the services
  <!-- ! почта не работает сразу -->
  <!-- ваще не описан пункт в этом гайде -->
  <!-- хорошее место для перехода в следующий раздел по сервисам? или нет? -->