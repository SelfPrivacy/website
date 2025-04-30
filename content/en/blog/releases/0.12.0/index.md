---
title: "Version 0.12.0 Release"
linkTitle: "0.12.0"
date: 2024-07-30
description: >
   Service configuration and monitoring
---

{{% alert color="info" %}}
This release is made possible with the support of [NLnet foundation](https://nlnet.nl/project/SelfPrivacy/)
{{% /alert %}}

## Highlights

- You can now change the settings of your services — this includes changing subdomains!
- Monitor your server's CPU, Network and RAM usage with the stats from your server itself.
- You can now see the memory consumption of your services.
- Recovery process now allows you to skip the provider token during recovery.
- View system logs from the app, without SSH.
- Jobs statuses (such as server rebuilds) are now updated in real time.

## Changelog

### Features

- Enabled the following languages:
  - Japanese ([#528](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/528))


- **Monitoring**: You can now view CPU, Network and RAM stats from the server ([#532](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/532))
- **Recovery**: You can now skip the server provider token during recovery ([#532](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/532), a step towards resolving [#450](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/450))
- **Recovery**: Allow setting the provider token after the recovery ([#532](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/532))
- **Providers**: You can now view the provider tokens status ([#532](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/532))
- **UI**: Add a notification if the app doesn't support the server API version ([#531](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/531))
- **Server**: Server logs screen ([#531](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/531), resolves [#521](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/521))
- **Services**: Allow viewing service logs from the service screen ([#532](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/532))
- **Services**: Service settings ([#531](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/531))
- Update DNS records after actions that potentially require DNS changes ([#531](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/531), resolves [#523](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/523))
- Use Websockets to update server jobs status ([#529](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/529), resolves [#522](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/522))
- **UI**: Allow selecting text from Markdown articles ([#524](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/524), resolves [#470](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/470))
- **Console**: Obscure auth headers from console logs ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482))
- **Jobs**: Implement NixOS garbage collection job ([#506](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/506))
- **UI**: List Tiles now have a circular border. ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482), resolves [#463](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/463))
- **Settings**: Added language picker to the settings ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482), resolves [#489](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/489))
- **UI**: Show the error screen when secret storage fails to load ([#504](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/504))
- **Console**: Added an empty view when there are no logs in console yet. ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482), resolves [#492](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/492))
- **Backups**: Show how much space a service uses on backup ([#500](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/500), resolves [#434](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/434))
- **Installation**: Add country names to installation process ([#501](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/501), resolves [#494](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/494))
- **Console**: Reworked app console. ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482))
- **UI**: Infobox draws itself in a single row if there is enough space. ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482))
- **Services**: You can now copy a link on the service page ([#461](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/461), resolves [#452](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/452))
- **Services**: You can now open the service screen by tapping the service disk usage card ([#446](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/446))
- **Installation**: Remove the "I already have a server" button after starting the installation ([#497](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/497), resolves [#414](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/414))


### Bug Fixes

- **UI**: Remove black bars on top of some pages ([#531](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/531))
- **UI**: Fix missing server settings page title ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482), resolves [#510](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/510))
- **Docs**: Update the manual on how to get token from the SSH ([#509](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/509), resolves [#471](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/471))
- **Packaging**: Flatpak builds didn't work ([#504](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/504))
- **Devices**: The new device key can now be selected and copied. ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482))
- **UI**: Fixed scrollbars on desktop builds. ([#482](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/482))
- **Backups**: Filter disabled services from create backups screen ([#499](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/499), resolves [#433](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/433))
- **UI**: Add a subtitle for the "Jobs list" button ([#462](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/462))
- **Docs**: Digital Ocean DNS used wrong manual


### Translation contributions


* Polish

    * Thary (3)


* Ukrainian

    * TabithiS (39)


* Estonian

    * Dmitri B. (35)


* Japanese

    * shirahara (566)


* Kazakh

    * TabithiS (509)


* Russian

    * Thary (2)
    * NaiJi ✨ (10)
    * Inex Code (82)


* Belarusian

    * Thary (33)
    * misterfourtytwo (28)

## Patch 0.12.1

### Features

- **Accessibility**: Add screen reader descriptions for graphs ([#554](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/554))
- **Jobs**: When Jobs websocket subscription disconnects, fall back to usual queries for two minutes ([#550](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/550), resolves [#542](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/542))
- **Metrics**: Implement disk usage metrics ([#538](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/538))
- **Developer settings**: Add server info to developer settings ([#560](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/560))

### Bug fixes

- **UI**: Disk chart had too many horizontal grid lines ([#560](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/560))
- **UI**: Progress bar used the same shade of gray regardless of user preferences ([#560](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/560))
- **UI**: Onboarding views were getting out of safe area ([#560](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/560))
- **App console**: When app logs are paused, on incoming queue overflow, the main buffer was cleaned up instead ([#560](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/560))
- **Installation wizard**: Implement better error messaging for providers token check ([#558](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/558), resolves [#508](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/508))
- **Server logs**: Show server logs timestamps in a local timezone ([#552](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/552), resolves [#540](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/540))
- **Backups**: Backups encryption key couldn't load ([#551](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/551), resolves [#543](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/543))
- **Services**: Make text gray for disabled service options ([#549](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/549), resolves [#544](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/544))
- **Services**: Do not show the service link for disabled services ([#548](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/548), resolves [#547](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/547))
- **Jobs**: Open the jobs screen when starting the system garbage collection ([#560](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/560), resolves [#541](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/541))

### Translation contributions

* Russian

    * NaiJi ✨ (1)
    * Inex Code (70)


* Estonian

    * Dmitri B. (65)


## Patch 0.12.2

### Vulnerability disclosure

This release contains a fix for a security vulnerability. We recommend updating as soon as possible.

[UnblvR](https://x.com/UnblvR1) discovered that the application used an insecure random number generator. This could allow an attacker to predict the random numbers generated by the application, which could lead to a variety of security issues.

While we believe the risk of exploitation is low, we recommend that you update the token on your original device:

1. Update the app to the latest version.
2. Go to the Devices screen at the "More" section.
3. Make sure that your device is named "Initial device". If it's not, do the steps on that initial device instead. If you don't have access to that device anymore, revoke the access for that device by tapping it in the list below.
4. Tap on the "Initial device". The app will ask you if you want to refresh the token. Tap "Confirm".

Only the token of the initial device might be vulnerable. Tokens of other devices and backups encryption key are generated by your server with a secure random number generator.

Servers created with this version and newer will not be vulnerable to this.

We would like to thank UnblvR for the responsible disclosure of the vulnerability.

### Features

- Allow refreshing device token for Server API ([#565](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/565))
- Upgrade Flutter to 3.24.0 ([#562](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/562))

### Bug fixes

- **i18l**: Resolve word puzzles ([#566](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/566))
- Use the cryptographically secure random number generator ([#565](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/565))
- Remove hardcode for recovery support articles ([#563](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/563), resolves [#251](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/251))
- Volume resize function didn't work due to logical error


### Translation contributions


* Estonian

    * Dmitri B. (9)


* German

    * Philipp Weiermann (23)


* Russian

    * Inex Code (24)


## Patch 0.12.3

### Features

- Dynamic icons for Android ([#585](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/585), resolves [#584](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/584))
- **DNS**: Handle CAA records ([#588](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/588), [#589](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/589))
- **i18n**: Enable Italian ([#593](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/593))
- Add new backups card descriptions ([#595](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/595), resolves [#587](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/587))
- Added skeleton loaders to several screens ([#589](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/589))

### Bug Fixes

- **recovery**: Check server location on the recovery of the server selection step
- **ui**: Many different UI fixes ([#589](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/589))
- **ui**: Backup timestamps are now in local timezone.
- **ui**: Fix hero icon position on mobile screens with cutouts ([#589](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/589))
- **ui**: Follow MD3 guidelines regarding FABs on NavigationRails ([#589](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/589))
- Change console timestamps to 24h format ([#596](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/596), resolves [#571](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/571))
- **ui**: Add a note regarding digital ocean email limitations. ([#600](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/600), resolves [#599](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/599))
- Hotfix for Cloudflare API changes ([#604](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/604))
- **ui**: Remove Expanded wrapper for the warning about disabled SSH ([#572](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/572), resolves [#568](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/568))
- **logs**: Implement json encode error handling ([#570](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/570), resolves [#569](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/569))


### Translation contributions


* Estonian

    * Dmitri B. (20)


* Italian

    * Genio (671)


* Japanese

    * shirahara (125)


* Russian

    * Inex Code (13)


* Slovenian

    * 22nds (39)
