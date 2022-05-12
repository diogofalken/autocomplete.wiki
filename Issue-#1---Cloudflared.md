# Cloudflared ([#1091](https://github.com/withfig/autocomplete/issues/1091))
## Issue description & Requirements
Due to the fact that cloudflared has been a tool that both group members used frequently and was not yet available via the completions on Fig, we decided to submit an issue to add it and make it available to all users.

Cloudflared contains the Cloudflare Tunnel command-line tool, which exposes applications running on your local web server to any network with an internet connection, without the need to configure DNS records or a firewall or router.

Cloudflare Tunnel's CLI can be quite complex, and with the installation of this autocompletion, users will be able to build Cloudflare Tunnel commands more easily. Currently, the user would see the following, with no assistance regarding the commands available:

![image](https://user-images.githubusercontent.com/39312512/168142321-3a611de4-f05f-46b1-805c-dfa3fc754f33.png)

We needed to pay close attention to all commands, subcommands, options, and default values in the CLI's documentation and `man` file in order to provide the most accurate autocomplete suggestions available. We had to dig deep through a large number of pages in this sort of way:

```
USAGE:
   cloudflared [global options] [command] [command options]

VERSION:
   2022.4.1 (built 2022-04-12T14:00:51Z)

DESCRIPTION:
   cloudflared connects your machine or user identity to Cloudflare's global network.
     You can use it to authenticate a session to reach an API behind Access, route web traffic to this machine,
     and configure access control.

     See https://developers.cloudflare.com/cloudflare-one/connections/connect-apps for more in-depth documentation.

COMMANDS:
   update     Update the agent if a new version exists
   version    Print the version
   proxy-dns  Run a DNS over HTTPS proxy server.
   service    Manages the cloudflared launch agent
   help, h    Shows a list of commands or help for one command
   Access:
     access, forward  access <subcommand>
   Tunnel:
     tunnel  Use Cloudflare Tunnel to expose private services to the Internet or to Cloudflare connected private users.

GLOBAL OPTIONS:
   --credentials-file value, --cred-file value  Filepath at which to read/write the tunnel credentials [$TUNNEL_CRED_FILE]
   ...

COPYRIGHT:
   (c) 2022 Cloudflare Inc.
   Your installation of cloudflared software constitutes a symbol of your signature indicating that you accept
   the terms of the Apache License Version 2.0 (https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/license),
   Terms (https://www.cloudflare.com/terms/) and Privacy Policy (https://www.cloudflare.com/privacypolicy/).
```

Due to the fact that fig is only available for MacOS, all testing were conducted on a MacOS-based device.
## Changes to the source code files
The feature was added in `src/cloudflared.ts`.

Since the file added was big with more than 2300+ lines we will just show an excerpt of just one of the commands. The command is `service` and manages the cloudflared launch agent.

In this file we defined all the available subcommands and the arguments accepted by this command.

![image](https://user-images.githubusercontent.com/39312512/168142402-c98cb335-7fe0-4074-a4ea-4de3326632e6.png)
## Design of the fix
Fig went to considerable lengths to ensure that any new autocomplete features were consistent and adhered to the same `type`.

The first thing we needed to establish was how cloudflared could be added to the autocomplete. For it, we began by analyzing existing tools on fig, such as `deno`, `git`, and `node`, in order to gain a better knowledge of what we might use and where we could begin.

After that, we looked at some of the recently closed PRs to see if the core contributors had any advice or pointed out any frequent problems.

We were optimistic that by taking this method, we could learn with all the information provided in the project and that we could assist and add the autocomplete for `cloudflared`.

**Plan of action:**

We began by implementing the commands in the order in which they appear in the cloudflared documentation:

		1. update
		2. version
		3. proxy-dns
		4. service
		5. help, h
		6. access
		7. tunnel

The first two were straightforward; we simply needed to specify the majority of subcommands, choices, and the relationships between the various arguments and options.

When we reached the `access` and `tunnel` commands, the real work began due to the absurd quantity of dependencies and subcommands within subcommands. This section required us to comprehend and utilize more advanced plugins given by the fig team. We were required to submit numerous suggestions and default values in this section. We really had to pay close attention to the chain of orders and their interdependencies. For instance, if you want to use the `—no-tls-verify` option, which disables TLS certificate verification, you must have defined the url using the `—url` option previously.

We had to test each completion individually to ensure that everything worked as planned and that we did not jeopardize the use of the cloudflared CLI tool by other fig users.

After ensuring that everything was operating well, we opened the PR ([#1137](https://github.com/withfig/autocomplete/pull/1137/)) and were required to adhere to all of the guidelines.

![image](https://user-images.githubusercontent.com/39312512/168142553-1147d279-619a-47bc-8387-4f8a7250b73c.png)

After the PR was opened the pipeline started verifying the added completion and passed with all green.

![image](https://user-images.githubusercontent.com/39312512/168142615-9bbfe2b6-e73a-487e-8d61-17e90280cf35.png)

Then `Fedeci` on of the core contributors that analyses all the PR commented that it was a nice addition and it was a huge work.

![image](https://user-images.githubusercontent.com/39312512/168142653-9e22506b-0155-4374-8bea-5f51b17bd8eb.png)

He then gave some feedback and requested some changes, after all was resolved he proceeded to merge the PR.

![image](https://user-images.githubusercontent.com/39312512/168142680-ecc70021-7f58-4560-be84-bfb06a1b2914.png)

This work and contribution reinforced our belief in the value of contributing to open source projects. If anything is missing and you require it, you may simply add it yourself. The fig community is so friendly and helpful that you forget about the massive mountain ahead of you! This effort aided in the thorough understanding of the cloudflared CLI and revealed capabilities that we were unaware existed.

In the end cloudflared addition was mentioned in fig newsletter:

![image](https://user-images.githubusercontent.com/39312512/168142714-e9830fd2-3c45-4dda-a3ba-8be2f4744a07.png)