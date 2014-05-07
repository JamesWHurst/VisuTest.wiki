## Summary

### Motivation

Unless you have the tool you want to use in mind already, we normally start with - not a desire to run a program - but rather a task that we want to accomplish. Particularly for users who have to switch between environments, platforms, and even departments, that decision of what tool to use for the job at hand, can be non-trivial. Beyond that - there is the question of what arguments to supply, what needs to be configured, what are the configuration settings that are appropriate for this day, this department, this box - a busy user might blow an entire, stressful workday just getting to the point of actually starting to deploy an actual tool. This scenario (or, if you will - this emotional state) is one of the motivating factors behind implementing MindTh for this domain.

### What

MindTh is a desktop application into which you simply say what you want, by entering it in Plain English. No - it's not a Siri. Voice-recognition is on the to-do list, but I've not wanted to be distracted by the unique ambiguity-resolution issues that that entails. The intent is for MindTh to understand your need, and respond. You can give it trivial commands ("Shut down at 3pm every day."), or something a little more interesting ("Setup this box to be like our standard mobile-app dev-box."). Depending upon the response that your request calls for, MindTh can respond with a textual answer, or it may present you with a graphical form for displaying, selecting, or entering information. For example: "What servers are up?" If you have had a conversation with MindTh previously, during which you informed him what you meant by "servers", and where those are located on the LAN or Internet, and how you expect those to be monitored such that it will know which have been "up" and which had some downtime -- MindTh may instantly show you a table or graph of those servers with a depiction that makes it instantly obvious to you how they've been performing.

Many of these questions cannot even be posed without having significant IT knowledge, but the intent is for, as much as possible, empowering the non-IT business professional to use MindTh freely, without unnecessary frustration with details. For example, let's say a server virtual-machine instance was bounced overnight to a different location. Heck - for that matter, what if they all got bounced (flood?) and this morning all IP addresses, and accessibility, has changed. But an IT staffer told MindTh at that time (that is, the instance of MindTh running on his laptop). MindTh has it's own, ultra-hardened secure cloud that saves it's knowledge in, so every instance within *your* organization shares in this. What that means is - MindTh already knows. You still get your report, gleaned in the appropriate way - fully exploiting the newer configuration.

The objective of MindTh, is to simplify your day.


#### Implementation

This is currently realized as an application program targeted toward the Windows, Linux, and OSX platforms. The source-code libraries primarily incorporate three programming languages: Java, C#, and F#. This is a work-in-progress at this point and not yet ready for deployment.


#### Status

The desktop-application source-code and the library binaries are undergoing a rework at this moment (as of 2014-5-6) and are scheduled to be uploaded on May 23rd. The initial language is just English, and the tested platforms are initially just the current versions of the two major Linux variants, OSX, and Windows 7, 8, and 2012.
