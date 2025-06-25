---
title: "How it works"
linkTitle: "How it works"
weight: 1
description: >
  The SelfPrivacy application is, roughly speaking, a set of instructions that change something on the server.
---

Self-hosting is when you install free alternatives on your own or rented servers (VPS) instead of using something like Google. This software is often more functional, private and secure.

Self-hosting can be troublesome even for experienced users.

## SelfPrivacy simplifies self-hosting

### Setting up a domain for the applications

Once you have configured your domain and copied the API key into the application your domain is managed completely automatically. Records are created for all services and updated if necessary.

### Not missing critical security updates

A once-configured server is not completely secure. Over time, bugs may appear in the services, and the server becomes susceptible to hacking. Responsible people regularly update their servers.

SelfPrivacy updates the server automatically. This includes system updates and major NixOS releases.

SelfPrivacy server daemon usually updates automatically, but sometimes you have to manually confirm a system configuration update.

Application installed from the repository (such as F-Droid or Google Play) updates automatically.

### Making regular backups

Each service's data is backed up individually. Backups allow you to repair broken servers and migrate from one server to another. All backups are encrypted, under the hood we use Restic.

Backups can be scheduled.

### Resource monitoring

You can monitor the current resource consumption through the app.

The application keeps track of the free space on the server disks and allows you to transfer data between them. If the partition is expandable, the app can automatically order more space after user confirmation.

### Managing service users

Each service has its own administrator interface that allows you to manage users.

## Why is it private?

- All transactions take place between your copy of application, your server, and your service providers. SelfPrivacy isn't involved. We don't know which providers you use, which server you've picked and which services do you use.
- All data is encrypted
- All backups of your services leave your server in a fully encrypted form. You can read more about this in our [privacy policy]({{< ref "/privacy-policy/" >}}).

## SelfPrivacy is made up of several parts

[The app](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app) interacts with hosting, DNS and backup providers using API tokens you enter and store in the app. _API tokens_ are almost the same as login and password, only for a program, not a person.

Hosting providers' servers come with some preinstalled Linux distribution. [We turn it into NixOS](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-infect) and [install our own API](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api).

SelfPrivacy API then gives you ability to interact with your server from the SelfPrivacy app. Normally you would run some commands in the server's console to install new services and create new accounts, but now you can do so with click on the button.