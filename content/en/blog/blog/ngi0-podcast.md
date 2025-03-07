---
title: "There would be no room for conflict if everyone in the world could exchange ideas without being watched"
linkTitle: "NGI0 Podcast"
date: 2025-02-12
description: >
  Tessel Renzenbrink and Ronnie Lam spoke to Kirill Zholnay and lead full-stack engineer Inex Code about the need for user autonomy, their crush on Deltachat, NixOS, the joy of receiving positive feedback and how SelfPrivacy is financed.
---

SelfPrivacy aims to make self-hosting accessible to non-technical users. Born out of a dream to enable every person on the internet to live free of Big Tech surveillance, it provides a simple solution to set up and manage your own server.

- [Listen to this podcast on the NGI0 Castopod!](https://podcast.nlnet.nl/@NGIZero/episodes/s01e06-selfprivacy-enabling-self-hosting-for-non-technical-users)

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Welcome to the NGI Zero podcast, where we talk to the people who are building the next generation internet.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Hi, I'm Ronnie Lam.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

And I'm Tessel Renzenbrink.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p> 

We're both from NLnet, a foundation which supports people who are working on a free and open internet.

Our guests today are Kirill Zholnay and Inex Code.

Kirill is the founder of [LoRaType](https://loratype.org/), a text messenger device using LoRa radio to communicate so you can chat independent of the internet. He's also the founder of SelfPrivacy, the project funded by NGI Zero we will be speaking about today.

Inex Code is the lead full-stack engineer at SelfPrivacy.

SelfPrivacy is a free application that helps you set up and manage your self-hosted services. The goal is to create an accessible tool that gives everyone the opportunity to create their own self-hosted infrastructure.

Hi Kirill and Inex, welcome.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Hello everybody, how are you?
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

If we talk about the internet, what are the key issues that you see today with the internet?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Oh, I am mature enough to remember the internet in the 2000s. Back then it was academic and decentralized, not commercial and centralized. It was about sharing information and not controlling users. Big tech didn't track your every move. Today the biggest problem is lack of privacy and it's getting worse. On the bright side, the European Union has improved things with GDPR, but it's unclear how well big tech is following the rules.

As a system engineer, I think even if you ask your data to be deleted, it will remain in backups and cold storage. There are also negative trends such as chat control.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

And how does SelfPrivacy contribute to addressing those issues?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

When ordinary users realize they are being tracked, they seek ethical services. Not so bad, they switch to another big tech company, maybe more ethical, but still centralized like [Matrix](https://matrix.org/), [Signal](https://signal.org/), [Proton](https://proton.me/), [Tuta](https://tuta.com/). In the best case, they discover open source self-hosting, but it's too hard to set up and maintain these services securely. Even for experienced IT professionals, we make self-hosting painless. SelfPrivacy's main goal is to enable ordinary users to own their private services without relying on big tech.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

And how do you offer this service? What does it look like?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

In IT terms, our project is like [Ansible](https://www.redhat.com/en/ansible-collaborative) and [Terraform](https://www.terraform.io/) combined into an easy-to-use app. Users simply sign up to the same service providers that professional system admins use. It's virtual server providers, DNS servers, and backup storage.

SelfPrivacy is not a service provider. We don't have any information about or access to the user's server. We know nothing about them. Our application is basically a set of scripts that set up, configure, and update user's server.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Okay, and so I was looking at it, and I really like the idea of having a lot of support from you to set up the self-hosting. And you tell me, as a system engineer, that you will not be able to see my data or my credentials, but how do I, as a non-technical person, know that it's true? You say you work with zero trust, but how can I verify that you don't know my stuff?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Inex, do you want to say something?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

It's an interesting question. First of all, we don't have any access to your server. Our application doesn't send any information to us. While the server downloads from our server the configuration for the server, the module is to set up all the services. These are all the same for everyone. If you have the skills to check the NixOS code, you can read it.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Yeah, so even if I personally can't check it, I can ask somebody who understands, who can read the code, to check it for me?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Yes, like everywhere in the open source.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

You can remove our application and use your server without us. You can update your server manually if you want. You don't need SelfPrivacy for it.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Yeah, thanks. That answers my question.

You just mentioned [NixOS](https://nixos.org/). Can you tell me a bit more about the NixOS ecosystem?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

NixOS is a declarative operating system based on the [package manager Nix](), which allows us to declare all the system configuration and service configuration in one place. As it is powered by a [Nix programming language](https://nix.dev/tutorials/nix-languagez), we were able to adapt the single configuration to address the needs of different users.

We have [a single Nix config](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-config), which loads the data of the user, like which services users want to launch, which configuration values does the user want, and using Nix language, we can modify the system without modifying the Nix files themselves on the user's machine. There are a lot of projects that are like ours. They try different approaches. There are projects like [YunoHost](https://yunohost.org/). They use Debian installation scripts and stuff like this, like in the usual style of how things on Linux are done.

There are projects that use [Docker](https://www.docker.com/), [Kubernetes](https://kubernetes.io/), and other container systems. And when the project started, we saw that and we tried to do this using NixOS. Because initially, SelfPrivacy was a hackathon project, so we tried to do this with Kubernetes, and it ended up badly.

So, as I know, we are the only project that tries to achieve this goal using Nix, and it is not easy. As for now, we see that if we try to use different approaches that are used by other projects, in many ways, it will be easier to implement, but advantages of using NixOS came out to be quite dramatic for us. And we are still sticking to this.
*We are trying to do stuff that wasn't done yet in this ecosystem.* I think we are doing quite good at this.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Shortly, we hate Docker and Kubernetes.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

We hear that a lot.

How do you handle updates? As a user, do I need to log in to the server itself? Or will that be done from the app front-end?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

There are two options. If you have automatic updates enabled, your server will update itself every day. If you disabled automatic updates, you will have to open the app and click a big shiny button, update server. And that's it. You will see the progress with the recent updates that we will release this week. You will see in real time the process of NixOS rebuilds.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

And that also handles major revisions of NixOS?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Could you please repeat?
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

And that also handles major revisions of NixOS like 23.11 to 24.05?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Well, previously, major releases of NixOS were such a pain for us because we had to switch channels. And it's not something you can quite automatically do with a single predetermined command. And in the previous year, we moved to using Flakes. And this allowed us to actually pin not just channel, but commit in the Nix packages. And now we may actually push updates of the new major releases.

The problem was that when a new major NixOS release comes out, there are incompatible changes in the configuration that must be addressed. And before, when the channel and configuration updates were separate, they were out of sync, and it caused problems. Now, as our configuration itself pins a NixOS version, we can update them at the same time. And nowadays, when you click update, it will just update to a new version.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

It's clearly for end user.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

We hide this from the user, well, because user doesn't really need to know about this, like these technical details. We just made it so you click a button and it updates.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Yeah, nice. And also, the setup is also very nice, that you handle it from an app on your phone, and the rest is being done automatically.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Can you tell us something about working on this project? What is hard about working on it?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

First of all, our technology stack is complex. NixOS, [Flutter](https://flutter.dev/), [Dart](https://dart.dev/), [Python](https://www.python.org/), [GraphQL](https://graphql.org/). Inex tell me more.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Well, that's a lot of technologies. And NixOS is quite niche. It's hard to find specialists in this field. And our needs with NixOS are quite advanced. So, *the hardest part here was to find people who are capable enough to actually implement our needs in the Nix language.*

How to implement different features such as single sign-on and others declaratively in Nix?

How do we integrate everything? One of the most difficult tasks is also integrating everything.

We have three layers. It's the Nix layer, [where we have our configuration](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-config). We have [API layer](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api), which connects the system itself with the application, which modifies the Nix inputs. And [the application itself](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app) is also quite complex.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Second, the mission is challenging. We are creating automated cloud hosting for non-technical users. And third, the other one is political. I am Russian by birth, was in Ukraine before the war. And now I am in Germany. Jetzt lerne ich Deutsch. Our team of six people is based in Georgia. It's difficult.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Talking about that, can you tell us something as to why you started making SelfPrivacy?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

I was amazed by the high level of privacy when I first saw [DeltaChat](https://delta.chat/). DeltaChat is my crush.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Sorry, one moment. Can you explain what is DeltaChat for people who don't know?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Improvise. He has better English.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

In a nutshell, DeltaChat is an email client, which behaves like a messenger, which also encrypts all the messages end-to-end. And it also allows group chats, and all the messages are encrypted. And it has quite a nice UX, UI.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

But the only way to achieve full privacy for DeltaChat is for both parties to use their own email servers. That was four years ago. There is still no easy way for non-technical users to set up their own mail server. SelfPrivacy does this in a few clicks and gives you unlimited email addresses for the cost of VPS. It's around 5 euros per month.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

And why do you think it is important to give non-technical users this possibility?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

They have no way to do it privately. I think only us. If you want an email server, what should you do?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Well, you might contact other people who can set up the server, but do you trust them? Is it private?

There are email server providers which will do it for you for money, but all your data is handled by them. *Do you trust them?*
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

You likely do not trust.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

That's a very good reason.

So earlier we talked about what the hard parts are of working on this project, but can you also tell me something that you really like about it?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Oh, we enjoy reading feedback, like "it just works", "it's magic". It's very motivating. Many people know the difficulty of setting up an email server and getting the DNS setting correct. *We just make it work.*
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

That's really nice.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Yeah, I like the zero trust model that you use, and also, I mean, you are creating a communication channel for people that do not trust other servers, other companies, and especially not the Signal and the Telegrams of this world. One thing that I was thinking is, do you also use an encrypted file system on the server? Because it might be possible. One of the options that you offer through Hetzner, for example, is that those companies look into the server and read the files that are in there. Or am I now describing a feature request?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Currently, users can choose Hetzner or DigitalOcean as their VPS provider. However, we plan to add [Proxmox](https://www.proxmox.com/en/) as a bare-metal server to increase independence and security. And then you can edit the encryption for the file system.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

I might also add that this is a feature request that we received, and we thought about it a lot. So the problem here is, for example, if we encrypt a virtual machine on [Hetzner](https://www.hetzner.com/), they might just dump the operating memory and extract the keys. So this encryption only protects the data at rest. So it actually won't protect anything, and you still have to trust the provider.

So that's why we are working on allowing you to set up SelfPrivacy on any provider or at your home. And only after that, we will add new providers to our application.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

For full privacy, you should use a dedicated server.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Yeah, true.

You're also working together with or making use of [deSEC.io](https://desec.io/), which is also another NLNet-funded project. Why did you choose them, and how does that work out for you?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

I say, but maybe Inex repeats more correctly. Firstly, we are using Cloudflare because they have a DNS API. Nobody has it, but NGI told me about deSEC, and we are happy to use it. Inex, could you repeat correctly?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Well, quite a lot of DNS providers have DNS API.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

They are not ethical. We are not sure they don't collect information.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

It is not ethical either, but we used it because it is only a DNS, so no user data actually passed through it. And it is really used because of the ease of its API.

At first, when it was SelfPrivacy was a prototype, so it was the first one that was supported, and then we added deSEC because we wanted a more private alternative, and we knew that it was also NLNet-funded. It was also the reason we chose it. And it was lucky for us that deSEC also has an API, and it works well with our application. And in the future, we are planning to add many more DNS providers, but it will take some time.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

If you have an ethical VPS provider, we will be happy.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Is running or having DNS inside the SelfPrivacy server, is that something that is or might be on the roadmap?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

We had talks about it, and it might be possible, but it's harder to implement. And here is a chicken and egg problem. How do we stop access to the server when it is not yet created? We still need DNS records to access it because we use TLS, encrypted connections, and we need a domain for that.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

What you might do, then, is use the initial hostname that is being set by the VPS provider.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Well, not every provider actually provides it. And the server also needs to actually learn this address somehow from itself and acquire TLS certificates for it. There are technical difficulties with this. Maybe it is possible to implement, but it is not in our priorities currently. Our current priority is to add more DNS providers and implement other features right now.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

It is not private. Upstream traffic can read.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

They can read the DNS requests?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Requests, yeah.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

What is your target audience? What people do you have in mind that should be using SelfPrivacy?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

My dream is everybody use family servers for a loved one. I am not a businessman. I am a bad marketing guy. I am just technical. I see the problem and I know how to fix it with technical possibilities.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Well, you are not entirely a bad marketing guy because I looked at your website and it is very clear. It is kind of funny, I think. And it has these really nice cartoons on it. Who made those?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

It is our designer, Nevfy. She is awesome. It is so young and so cool.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

It is presented really nice and as I said, it also really explains what SelfPrivacy does.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

We are not sure. Even IT guys don't understand what we are doing and why. I don't know why. It is because we are here.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Talking about business, what steps are you taking to ensure the longer-term sustainability of your projects?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

I think about it every time. This project is expensive for me. I spent a lot of money and time for it but I didn't see an ethical way to monetization. We don't want to be engaged with a service provider because it is not zero trust. We don't want to know our clients.

Maybe we can create a subscription in the marketplaces. For example, Google Play Market We tried to publish our software to the Apple Store but we were banned or something else. Nobody responded to us. But I want SelfPrivacy free always for Android users. It's very critical.

Maybe we can add a commercial project in the SelfPrivacy-like platform. For example, some data analytics. I don't know. Now we have a platform for any open-source software which allows NixOS. And I like that. If you have some business mentor I will be happy to speak with them.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Actually, we do. The NGI Zero Coalition also offers practical support. One of those supports is organizations like Apple or CCT they offer mentor support for business models. We could definitely help you with that.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Awesome.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

And did you think about a donation model?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

I don't believe that. I know nobody who can earn with donation. Maybe I have a lack of information. But I know one. It was... If you know [TOGAF ArchiMate](https://www.opengroup.org/archimate-forum/archimate-overview) program it's enterprise architecture software and they can live on donation.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

If I understand correctly you are basically funding this yourself, right?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Yeah.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

You're paying people to develop it.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Yeah, I'm paying every week. For Georgia it's fine. It's impossible to do in Europe. Europe is too expensive.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

So you have other businesses where you earn the money and then you just put it into SelfPrivacy?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Yeah, you're right.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

That's true dedication.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

It is, yeah. And I can also recommend doing some donation model putting a donation button on your website because I'm very sure that there are donors out there that really believe in privacy and would like to fund you.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Okay, thank you. But I need help with it. And I'm afraid that Google banned us because Google don't like donation on the site.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Google doesn't like it when you put links or use payments outside of the Google system. So we might add it to the Android flavor donation button. But speaking with Google Play, maybe it will be easier just to make an application paid in the Google Play and free in the F-droid like, for example, OsmAnd does.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

Yeah. What are the next steps for SelfPrivacy?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

At the moment, SelfPrivacy offers services such as email, video meetings, password management and file server. We are planning to add more communication and collaboration services in particular Fediverse services such as [PeerTube](https://joinpeertube.org/), [Mastodon](https://joinmastodon.org/) and [Castopod](https://castopod.org/).
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

What I really like about that list of projects is that you are choosing truly open-source projects. Yeah, that's an amazing list.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

I might say that *we add services that we use ourselves* because we all are self-hosters with a large experience. Me, for example, I self-host for years already and I know all the pain of setting everything up on different systems how it is actually not always easy to maintain everything.

It might be easy to set up something but maintaining is a chore and sometimes it is not a chore you actually want to do. But you have to, because, for example, there are security advisories, there are updates that you have to apply, you run out of space, something is down, you have to up this and sometimes it's just sad seeing all of this.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

What can the listeners of our podcast do to help you to bring your project further?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Just install SelfPrivacy, communicate with your loved ones via DeltaChat, and escape big tech surveillance. Send me a nice message on DeltaChat if you want. When I want to speak with someone I want to send an email to the private server. I have a private server. I want everyone to have a private server.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

That's really nice. Can you tell us something about how NGI Zero helped your project?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

NGI Zero has been a lot of help. First of all, *it's confirmation that we are doing the right thing*. When I look at other projects that NGI has supported, I feel that there is still hope for privacy on the Internet.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Can you give advice to people who are also considering to apply for NGI Zero?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Be brave. Apply and don't be afraid to discuss your ideas. Your idea could be a breakthrough. It could change everything for the better. Unfortunately, many IT professionals are too shy.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

That's beautiful advice. To go back to the start of this conversation we asked you both what are the issues today with the Internet. You are giving a slice of the solution by creating and maintaining SelfPrivacy. Do you see any other initiatives or trends that are contributing to improving the Internet a bit?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Maybe I'm too pessimistic. So far, all I can see is that privacy is getting worse. I've also heard that NGI might have funding problems but I hope for the best and we will continue to develop SelfPrivacy as much as I can.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

If we are to solve the problems of privacy on the Internet what should be done? What would be the fundamental steps that would improve it?
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Inex?
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

My first thought is that it's educating people about privacy, about their data, about how the data is processed, what can be done with it. Because *Big Tech did a great job at educating people of their own paradigm*. It is hard for people to move to actually private services. Federated protocols are very confusing for ordinary people. We see a lot of problems people have, things like choosing a server, what server do I have to choose? What is a server anyway? And a lot of people... I'm not sure about places like Germany. I heard that in Germany people really like privacy. But in other places it is a common thing to hear, like "I don't have anything to hide!" It's hard to actually change this mind usually, from the people.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

NGI has supported a lot of great independent initiatives. The best thing you can do is keep doing this for the long term and make the Internet healthier.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

Yeah, I think that's a good combination of solutions. On the one hand to educate the end users and on the other hand make the Internet actually better so that they have something to choose from. It's really good advice. Thank you. Do you have any more questions, Ronny?
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>

No, I think this was a wonderful conversation about a very interesting project.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Thank you. I can end it. There would be no room for conflict if the world could exchange ideas without being watched. People can all agree on anything when there is no asymmetry of access to information.
</p> </div>

<div class="phrase tessel">
<h5>Tessel</h5>
<p>

That's beautiful. That's a beautiful way to work towards. Well, thank you Kirill and Inex very much for this great conversation and even more for the SelfPrivacy project that you are working on because it's really contributing to a better Internet for all. Thank you very much.
</p> </div>

<div class="phrase kirill">
<h5>Kirill</h5>
<p>

Thank you.
</p> </div>

<div class="phrase inex">
<h5>Inex</h5>
<p>

Thank you.
</p> </div>

<div class="phrase ronnie">
<h5>Ronnie</h5>
<p>
Большое спасибо!
</p> </div>

---
- [SelfPrivacy NGI0 Project Page](https://nlnet.nl/project/SelfPrivacy/)
- [NGI0 Support Services](https://nlnet.nl/NGI0/services/)
