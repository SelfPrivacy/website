---
title: "Installation"
linkTitle: "Installation"
weight: 1
description: >
  Prepare for installation: buy a domain, register accounts, generate access tokens
aliases:
- /en/second
- /en/getting-started
---

## Overview

The SelfPrivacy server is created within an hour. **It is available only in cloud hosting.**

Delegating installation risks your privacy and security.

#### To start, you need these things:

##### Money on the card: $15 to start and ~ $5 per month

SelfPrivacy app is free, but hosting and domain name registrars are not.

##### Passport (optional)

The hosting provider may ask for proof of identity when you sign up.

In addition, European jurisdiction requires to [know your customer](https://en.wikipedia.org/wiki/Know_your_customer).
Providing photos or photocopies of documents to anyone online is a bad practice that we condemn.

##### Prepare a password manager

You will register many different accounts. `Qwerty123` or `VerySecurePassw0rd` are very bad passwords. A good password is a passphrase:

`expert repose postwar anytime glimpse freestyle liability effects`

Or strings like:

`}Rj;EtG:,M!bc4/|`

It's a good security practice to store passwords in a password manager such as [KeePassXC](https://keepassxc.org/download/). This way, you have to remember only a single password: the password manager's master passphrase.

## Guide steps

[Step 1: Domain](#step-1-domain)

We will be [purchasing a domain](#purchasing-a-domain), then [connecting it to the DNS provider](#chose-dns-provider).

[Step 2: Generating API access tokens](#step-2-generating-api-tokens)

We will generate three tokens:

- [DNS provider token](#generate-dns-provider-token)
- [Hosting provider token](#generate-hosting-provider-token)
- [Backup provider token](#generate-backup-provider-token)

[Step 3: Installation](#step-3-installation)

Launch the SelfPrivacy application and begin the installation process using the accounts and tokens you've prepared.

---

## Step 1: Domain

**Domain** — a registered text name that links to the IP address of a server.

As an example, `Wikipedia.org` and `SelfPrivacy.org` are domains.

```
    domain    links to  IP address
SelfPrivacy.org  -->  135.181.45.111
```

## Purchasing a Domain

### Choose a Domain Registrar

- [SelfPrivacy Forum: How to choose domain name registrar](https://forum.selfprivacy.org/t/how-to-chose-dns-provider/99)

As an example for the guide, we will use [Porkbun](https://porkbun.com).

### Choose a domain

Domains support hundreds of extensions such as `.com`, `.me`, `.love`, `.rock`, etc.

- Always check the annual renewal price, as it can significantly exceed the initial purchase cost
- A normal domain price is $8-15 per year
- Choose a name that's easy to dictate over the phone and to put on a business card

## Choose DNS provider

**DNS provider** — is the control center for routing all services under your domain.

It's like an address book.

For example, it can configure links such as:

- `cloud.your.domain` -> your **file-cloud service**
- `password.your.domain` -> your **password manager service**

##### **We support three DNS providers:** pick one from the list below

| Provider                                                                   | Privacy Law                                                                                  | Tracking | Jurisdiction |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------- | ------------ |
| [deSEC](https://desec.io/)                                                 | [GDPR](https://gdpr.eu/)                                                                     | No       | 🇩🇪 Germany   |
| [DigitalOcean DNS](https://docs.digitalocean.com/products/networking/dns/) | [GDPR](https://gdpr.eu/), [CLOUD Act](https://en.wikipedia.org/wiki/Cloud_Act)               | Yes      | 🇺🇸 USA       |
| [CloudFlare](https://cloudflare.com)                                       | [GDPR](https://gdpr.eu/), [CLOUD Act](https://en.wikipedia.org/wiki/Cloud_Act)               | Yes      | 🇺🇸 USA       |

## Get nameservers from DNS provider

**Nameservers** — are pointers that tell the internet which `DNS provider` manages your domain.

We need to get `Nameservers` from the `DNS provider`, then paste them to your `Domain Registrar` provider.

{{< tabpane text=true >}}
  {{% tab "deSEC" %}}

### **If you chose deSEC:** How to get nameservers

1. Create a [deSEC](https://desec.io/) account

2. Go to the [domains page](https://desec.io/domains)

3. Click on the **plus** button
{{< imgproc desec_add_domain Fill "1273x750" />}}

4. Enter your domain name. Click **Save**

5. Copy the names obtained in the **Nameservers** field
{{< imgproc dns_add_domain2 Fill "1273x862" />}}

You will get the `Nameservers`.
For our example, they are:

- `ns1.desec.io`
- `ns2.desec.org`

You'll use them in the next step.

**The nameservers you receive might be different.**

{{% /tab %}}
  {{% tab "Cloudflare" %}}

### **If you chose Cloudflare:** How to get nameservers

1. [Create an account](https://dash.cloudflare.com/sign-up)

2. Go to [this link](https://dash.cloudflare.com). On the left menu, click **Websites**, then the blue **Get started** button.
{{< imgproc cloudflare_dns_add_domain_1 Fill "1270x507" />}}

3. Select the **Free** plan and click **Continue**
{{< imgproc cloudflare_dns_add_domain_2 Fill "1271x1131" />}}

4. On the **Review DNS records** tab, don't change anything. Click **Continue**
{{< imgproc cloudflare_dns_add_domain_3 Fill "1280x1028" />}}

5. Copy the **nameservers**, paste them to password manager. Then click **Continue**
{{< imgproc cloudflare_dns_add_domain_4 Fill "1269x1216" />}}

6. On the final page, click **Finish later**
{{< imgproc cloudflare_dns_add_domain_5 Fill "1273x519" />}}

You will get the `Nameservers`.
For our example, they are:

- `alberto.ns.cloudflare.com`
- `michelle.ns.cloudflare.com`

You'll use them in the next step.

**The nameservers you receive might be different.**

{{% /tab %}}
  {{% tab "DigitalOcean DNS" %}}

### **If you chose DigitalOcean DNS:** How to get nameservers

1. [Create an account](https://cloud.digitalocean.com/registrations/new)

2. Create a **New project**, then go to manage the new project

3. Click the **Create** button at the top, and select **Domain/DNS**
{{< imgproc do_add_domain Fill "1275x1034" />}}

4. Enter your Domain
{{< imgproc do_add_domain2 Fill "1042x334" />}}

5. Click **Add Domain**.

You will get the `Nameservers`.
For our example, they are:

- `ns1.digitalocean.com`
- `ns2.digitalocean.com`

You'll use them in the next step.

**The nameservers you receive might be different.**

{{% /tab %}}
{{< /tabpane >}}

## Configure Nameservers in Domain Registrar

DigitalOcean has a [good guide](https://docs.digitalocean.com/products/networking/dns/getting-started/dns-registrars/#instructions) for many popular registrars. Even if you are not using DigitalOcean for DNS, this guide can help you!

Here are the instructions for [Porkbun](https://porkbun.com), but you can use your domain registrar; the steps should be roughly similar.

1. Go to the **Domain management panel**.
{{< imgproc porkbun Fill "626x287" />}}

2. **Hover over** the purchased domain and click **DNS**.
{{< imgproc porkbun2 Fill "626x287" />}}

3. In the Domain management panel, find the **Authoritative nameservers** setting.
{{< imgproc porkbun3 Fill "626x287" />}}

4. Click **Edit**.

5. Enter the `Nameservers` obtained in the previous step.

**Most changes happen in minutes but sometimes they need up to 48 hours.**

---

## Step 2: Generating API tokens

**API tokens** — are almost the same as login and password, only for a program, not a person.

SelfPrivacy application uses them to manage services in all accounts instead of you.

We will generate three tokens:

- [DNS provider token](#generate-dns-provider-token)
- [Hosting provider token](#generate-hosting-provider-token)
- [Backup provider token](#generate-backup-provider-token)

**Store all your tokens in the password manager!**

## Generate DNS provider token

To manage the Domain, SelfPrivacy needs a `DNS provider` token, not a `Domain registrar` token.

{{< tabpane text=true >}}
  {{% tab "deSEC" %}}

### If you chose deSEC: How to get a token

1. Go to the [**Token management**](https://desec.io/tokens) tab.

2. Click on the round **Plus** button in the upper right corner.
{{< imgproc desec-tokenmanagment Fill "1228x725" />}}

3. **Generate New Token** dialogue will be displayed. Enter any **Token name** you wish. Advanced settings are not required, so do not touch anything there.

4. Click on **Save**.

5. Make sure you save the token's **secret value** as it will only be displayed once.
{{< imgproc dncsec-copy Fill "626x287" />}}

{{% /tab %}}
  {{% tab "Cloudflare" %}}

### If you chose Cloudflare: How to get a token

You can choose the video tutorial or the detailed text description.

{{< video src="Cloudflare" muted="true" autoplay="true" autoplay="true" loop="true" >}}

1. Go to the [Cloudflare dashboard](https://dash.cloudflare.com/)

2. Click on the **profile icon** in the upper right corner. For the mobile version:
click on the **menu** button with **three horizontal bars** in the upper left corner

3. From the menu that appears, click **My Profile**

4. In the **My Profile** menu, select **API Tokens**
{{< imgproc cloudflare-my-profile Fill "626x287" />}}

5. Click on the **Create Token** button

6. Scroll down until you see the **Create Custom Token** field and the **Get Started** button on the right side.
Press it.

7. In the **Token Name** field, give your token any name

9. In **Permissions**. Click on the blue label at the bottom **+ Add more**

10. Copy the settings shown in the screenshot below

<details>
   <summary>Text settings description</summary>

First line: **Zone**, **DNS**, **Edit**

Second line: **Zone**, **Zone**, **Read**

</details>

{{< imgproc cloudflare-permissions Fill "628x203" />}}
Your selection must look like this.

11. Next, look at **Zone Resources**. Below this heading there is a line with two fields.
The first should be **Include**, and the second should be **Specific Zone**.
Once you select **Specific Zone**, another field will appear on the right. Here you select your domain.

12. Scroll to the bottom and click the blue button **Continue to Summary**.

13. Check that you have selected everything correctly. You should see a line like this:

```your.domain - DNS:Edit, Zone:Read```

14. Press **Create Token**

15. Copy the created token

{{% /tab %}}
  {{% tab "DigitalOcean DNS" %}}

### **If you chose DigitalOcean DNS:** How to get a token

1. Go to [DigitalOcean **API** menu](https://cloud.digitalocean.com/account/api/tokens). Click **Generate New Token**

{{< imgproc do_dns_create_token Fill "1039x492" />}}

4. Set **Expiration** to **No expire**.
**Scopes** to **Custom Scopes**.

{{< imgproc do_dns_create_token2 Fill "1037x736" />}}

5. In the Custom Scopes token rights menu, select only **domain**

{{< imgproc do_dns_create_token3 Fill "688x988" />}}

6. Click **Generate Token**.

{{< imgproc do_dns_create_token4 Fill "636x290" />}}

7. **Copy the token**.

{{% /tab %}}

{{< /tabpane >}}

## Generate Hosting provider token

##### **We support two Hosting providers:** pick one from the list below

| Parameter | [Hetzner](https://www.hetzner.com) | [DigitalOcean](https://www.digitalocean.com) |
|-----------|------------------------------------|---------------------------------------------|
| **Passport/ID required** | Yes | No |
| **Governing laws** | [GDPR](https://gdpr.eu/), EU | [GDPR](https://gdpr.eu/), U.S. legislation |
| **Logs collected** | System logs only ([Privacy Policy](https://www.hetzner.com/legal/privacy-policy)) | Google Analytics on the site ([Privacy Policy](https://www.digitalocean.com/legal/privacy-policy)) |
| **Data disclosure** | Does not disclose (GDPR-compliant) | May disclose under the U.S. CLOUD Act |
| **Average monthly price**<br>(2 vCPU · 2 GB RAM · 50 GB SSD) | \$8 | \$17 |
| **Payment methods** | Credit card, SWIFT transfer, SEPA | Credit card, PayPal, Google Pay |
| **Available locations** | Finland, Germany, USA | Germany, USA, Netherlands, Singapore, United Kingdom, Canada, India, Australia |
| **Email Issues** | E-mail service becomes available with a delay | E-mail service not available |

{{< tabpane text=true >}}

  {{% tab "Hetzner" %}}

### **If you chose Hetzner:** How to get a token

1. [Register an account](https://accounts.hetzner.com/signUp)

2. Visit the [hetzner console page](https://console.hetzner.cloud/)

2. Create a project

3. **Point the mouse at the side panel.** It should open and show you menu items. Click on **Security** (with a key icon).
{{< imgproc hetzner Fill "1185x571" />}}

4. At the top of the interface click on **API Tokens**

5. On the right side press the **Generate API token** button

6. Enter any name in the **Description** field

7. In **Permissions** select **Read & Write**
{{< imgproc hetzner2 Fill "558x382" />}}

8. Click **Generate API Token**

9. Save the token
{{< imgproc hetzner3 Fill "556x235" />}}

{{% /tab %}}

  {{% tab "DigitalOcean" %}}

### **If you chose DigitalOcean:** How to get a token

{{% alert title="Do not reuse tokens!" color="warning" %}}

this is tab bug

If you're using DigitalOcean as your DNS provider: do not use a previously created token.

We will generate tokens with different permissions for security reasons.

{{% /alert %}}

1. Go to [DigitalOcean **API** menu](https://cloud.digitalocean.com/account/api/tokens). Click **Generate New Token**

{{< imgproc do_dns_create_token Fill "1039x492" />}}

4. Set **Expiration** to **No expire**.
**Scopes** to **Custom Scopes**.

{{< imgproc do_dns_create_token2 Fill "1037x736" />}}

5. In the Custom Scopes token rights menu, select:

- `account`
- `block_storage`
- `block_storage_action`
- `droplet`
- `image`
- `monitoring`
- `regions`
- `sizes`
- `uptime`

{{< imgproc do_hosting_create_token Fill "1040x1176" />}}

**Double check that you select the correct rights! Total Custom Scopes must be 25.**

6. Click **Generate Token**.

7. **Copy the token**.

{{% /tab %}}

{{< /tabpane >}}

## Generate Backup provider token

[**Backblaze**](https://www.backblaze.com/sign-up/cloud-storage?referrer=getstarted) — is a Backup provider for storing your data.

SelfPrivacy makes only encrypted backups, so your information stays secure.

1. [Register an account](https://www.backblaze.com/sign-up/cloud-storage?referrer=getstarted)

2. You may be asked **Select Your Backblaze Solution**, select **B2 Cloud Storage**

{{< imgproc b2b Fill "1089x515" />}}

3. Choose a storage location **closer to your server location**

{{< imgproc b2b_create_account Fill "530x738" />}}

4. Visit the following [link](https://secure.backblaze.com/app_keys.htm) (This page only allows you to log in to an existing account, not to create one)

5. Click on the blue **Generate New Master Application Key** button

6. Copy **keyID** and **applicationKey**

```
keyID: 17bd5c965c64                        <-- Like this one

applicationKey: 0047342ef1ab5da253d3e8fd   <-- And like this one
```

---

## Step 3: Installation

Open the SelfPrivacy app. Enter the setup wizard. It's time to use the tokens we obtained earlier.

The application will prompt you to choose the server location and specifications. We recommend selecting a server closer to your current location.
If you have around 5 users, a server with minimal specifications will be sufficient.

The application will prompt you to create a master account that will act as the administrator. Save the account password in a password manager, such as [KeePassXC](https://keepassxc.org/download/).

At the end, click "Create Server", the process may take up to 30 minutes.

If something goes wrong, contact the [support chats]({{< relref "/docs/FAQ/_index.md#how-to-get-help" >}}).

### After installation, we recommend creating a server recovery key

If something happens to your device, with the recovery key, you can seamlessly connect to the old server.

In the app, go to the "More" menu, then "Recovery Key". Click "Generate Key".

You will see a list of words — this will be your key. Save it in a password manager, such as [KeePassXC](https://keepassxc.org/download/).
For security reasons, the application does not allow copying the key.

**Remember, possessing this key gives an attacker full access to your server.**
