---
title: "How it works"
linkTitle: "How it works"
weight: 1
description: >
  The SelfPrivacy application is, roughly speaking, a set of instructions that change something on the server.
---

## What is selfhosting

Self-hosting is when you install free (as in freedom) alternatives on your own or rented servers (VPS). Instead of using something like Google. This software is often more functional, private and secure.

Self-hosting can be troublesome even for experienced users.

<!-- сюда бы инфографику -->

## SelfPrivacy consists of two parts:

- [A backend daemon running on your server](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api)
- [App interface](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app)

## SelfPrivacy automates these steps:

### Setting up a domain for the applications

Once you have configured your domain and copied the API key into the SelfPrivacy application — your domain is managed completely automatically:

- Records are created for all services;
- Updated if necessary;

### Configuring a TLS certificate

SelfPrivacy uses a certificate from [Let's Encrypt](https://letsencrypt.org/), the world's most popular provider trusted by millions of web portals. Security of communication with your server is ensured by TLS ≥ v.1.2, like in banks.

### Not missing critical security updates

A once-configured server is not completely secure. Over time, bugs may appear in the services, and the server becomes susceptible to hacking. Responsible people regularly update their servers. SelfPrivacy updates the server too. This includes system updates and major NixOS releases.

SelfPrivacy server daemon also needs to be updated when we add new functionality or fix bugs. Updating often happens automatically, but sometimes you have to manually confirm a system configuration update to make the new features work.

Application installed from the repository (such as F-Droid or Google Play) updates automatically.

### Making regular backups

Backups allow you to both repair broken servers and migrate from one server to another. All backups are encrypted, under the hood we use Restic. Each service's data is backed up individually.

Backups can also be done automatically at user-defined intervals.

### Making sure there is enough free disk space and other resources

The application keeps track of the free space on the server disks and allows you to transfer data between them. If the partition is expandable, the app can automatically order more space after user confirmation.

When there are a lot of users or services, the server can start to slow down.

Through the application you can monitor the current resource consumption, and soon it will be possible to order an upgrade of the virtual machine.

### Managing service users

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
