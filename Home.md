Here I will be discussing Azure Logic Apps and some of the pitfalls I've come across while using them.

# Description
Logic Apps are one of the 'serverless' options in the Azure Cloud platform which allows you to quickly build workflow solutions without having to write any code (codeless). Lets start by digging into that definition first:

* Azure Cloud - hopefully by now you have heard of Azure. It's Micrsoft's cloud platform with different IaaS and PaaS offerings (SaaS too)
** Logic Apps fall in the PaaS (Platform as a service part of Azure)  
* Serverless - obviously somewhere there's a server running this solution, but as an end user you don't have to worry about it. There's no networking to get straight or OS to patch. All of that is handled for you
* Codeless - Again, somewhere in the world code for your solution exists. The beauty of Logic Apps (and similar platforms) is that you're abstracted from it. Meaning if writing a million lines of code isn't interesting to you there's no problem. Logic Apps should still be a tool in your tool box.

The Logic App platform has many pre-built connectors that will allow you to connect to different services, both within Azure and external to Azure. You can do things like reading/writing to Azure Storage or post out to Twitter (and a 'million' other things). Azure also provides you with ways to connect to other systems as long as they have externally available APIs (there are also ways to access internal APIs, but we'll get to that).

# Audience
I'd love to say that Logic Apps are for everyone, but that's probably not 100% accurate. Anyone with a basic understanding of how the internet works and with a mind for solving problems can probably get started fairly easily, but as the problems become more complex so will the solutions and there are a couple of programming concepts that will help guide you along the way. The aim of this repo/wiki is to help explain those concepts and the pitfalls as I have come across them. That said, the purpose/point of workflow platforms like this is to get more people, especially those closest to the problem, involved in solving problems. Just don't expect to get everything 100% right, or the best/most efficient solution if you're not familiar with some of these concepts.

# My Background
By trade I'm a developer. Currently I manage a team of developers working in the Microsoft stack. One of the projects that I'm working on is building out a platform for integrating systems. Our approach has been to use PaaS solutions as much as possible and only 'write code' when needed. This means we're doing a lot with Logic Apps. We have come across many challenges and didn't see many people writing about this yet, so I thought I'd put some of these issues together in the hopes that it would help other people starting out like we have.

# Table of Contents
[1. Start Here](https://github.com/cwargula26/logic-apps/wiki/Start-Here)