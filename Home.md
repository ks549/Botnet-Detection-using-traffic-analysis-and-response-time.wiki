It is basically an advanced version of Bot catch where we use the combination of
Bot traffic with response time. The main objective is to implement a system that detect a
bot that are using an IRC based command and control channel for communicating with the
bot master. This application will be used to identify if the host is bot-infected or not based
on the analysis of message and if any probability for risk the application will further check
its response time to confirm that the system is under threat. The project is important
because, with the increase in botnets, users are unaware that their systems have been
compromised. Therefore, there is a need to implement a system that identifies a bot infected
host.

This application is proposed to alert the user if any malfunction in the
system due to bot. In this a bot is created using Pircbot framework. This bot perform
malicious activities like access the system details, time and status of the system and send it
to the bot master. Bot master create a channel in the IRC command and control server. The
bots will join the master created channel using the IRC client chat for obtaining commands
from the bot master. It is a push-based method where the bot master pushes commands to
the bots and the bots respond to these commands.
The IRC chat used for this project is mIRC chat application and “irc.freenode.net” will
be used as an IRC server. The bot will connect to the “irc.freenode.net” server and
communicate with the bot master using the mIRC client application. The application will be
implemented using an algorithm which will scan for the messages transferred between the bot
and bot master.

The algorithm implemented in this project is based on two fact. They are
1. All bots belonging to a Bot master will receive the same command.
2. All bots will perform the same instruction as commanded by Bot master and
they will respond in turn to the Bot master.