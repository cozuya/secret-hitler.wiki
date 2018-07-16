![header](https://cdn.discordapp.com/attachments/335071937350860801/357617077881667584/hello1234.jpeg)  

***

> - [List of the current Moderators](https://github.com/cozuya/secret-hitler/wiki/Moderation#administrators-2)

# 🌀Moderation Guidelines:

 
Moderators may have a GitHub account and be subscribed to the entire repository for updates. In game, moderators may also enable the "Show Right Sidebar in Game" setting to monitor lobby chat.

Moderators must be ambassadors for the game and must behave respectfully at all times towards players new and old, other moderators, and even players who need to be banned.

[Blacklisted word fragments list](https://github.com/cozuya/secret-hitler/blob/master/iso/blacklistwords.js) - Let me know if you can think of obvious ones that need to be added here.  Patterns that match any of these cannot be used for usernames or game names.

Moderators must enforce the Terms of Use. Enforcement should include a warning (or multiple warnings depending on the severity of the offence) before any action is taken. Please note all warnings in the Mod Log as well in the appropriate discord channels/servers. If any non urgent action needs to be taken against a player and that player is currently in a game, please be nice and wait until that game is done. If you do not have time for that, please at least inform the game through observer chat. Moderators have a designated discord channel to discuss any issues.

> ### Privacy Policy - general
>
>Your encrypted password is securely stored and is not accessible by anyone. Your user name or any chats you've made is not publicly accessible and not indexed by search engines. Moderators have access to see your IP address on a private moderation panel - this is used solely to guard against cheating and is never publicly available.
>
> ### Privacy Policy - email addresses (verified accounts)
>
> - Email addresses are used for ONLY the following actions: verifying your account, and resetting your password.
> - In no circumstances will your email address be used for anything other than the above including any sort of mass "email blast".
> - Only administrators have access to see your email address.
> - Your email address will never leave the site/will never be given away or sold.
>
> ### Terms of Use - general
>
> Be nice.
>
> **No player abuse.** This means insulting or attacking players who don't play exactly the way you wanted. Breaking this can and will result in bans.
>
> Language used must be acceptable in "normal" US-style civil discussion. Words like "retard" are not allowed in any circumstance. Think "if I talked like this in public at work/school, would I get in trouble?" and if so, clean it up. Explicitly disallowed stuff: homophobic/racist/sexist/nazi/anti-religious-group content. **No hate speech.**
>
> Play to win for the team you're dealt. Be a good loser and a gracious winner.
>
> **Don't AFK or rage quit.**
>
> Don't leave an ongoing match unless another player has left, been removed, or has been AFK for at least 3 minutes. Breaking this will result in bans.
>
> **Don't cheat.**
>
> Don't collude or multiaccount. Don't try to turn away newbies from your games. Don't attempt to circumvent things like not being able to select text from the gamechat or screenshotting/uploading your role. No typing into chat what your role card looks like i.e. "I'm the old lady lib". No TOR users. Public game chat must be in a language that all players know.
>
> ### Terms of Use - usernames
>
>Usernames must not consist of ethnic slurs, religious intolerance, or content that is pornographic, obscene, or abusive. Usernames that do not adhere to these rules may be toggled to private-games-only or banned by moderators, however, memey usernames such as "HutlerDidNothingWrong" or "dickbutt" are probably OK. If you wish to sign up with a username that is not allowed, please do us all a favor and toggle on "Private game player only" when setting up an account.
>
> ### Terms of Use - player uploaded cardbacks
>
>Everything in the general terms of use, plus: no pornography or anything not safe for work, no nazi imagery whatsoever including images of historical figures (very slight exemptions for parody may be OK on a case-by-case basis - no swastikas), no images/screenshots of the game itself to attempt to trick people (no matter how amusing it is..).
>
> ### Terms of Use - private games
>
>While some leeway may be given at moderator discretion, private games are still subject to the above site rules. Private games are not really private in that anyone can observe them, but only seated players and moderators can see chat. If you are here only to play private games and desperately need to call people NSFW things in chat or name yourself inappropriately, please make sure you check the "private game only" option when signing up, or convert yourself to that option in the game settings screen.

## Current moderator panel UI details:
![modpowers](https://user-images.githubusercontent.com/29495634/30305534-619d6b74-9741-11e7-88ba-db46bddaa080.png)

A page in the main section that has a list of all logged in players, and their IPs. Their names are coloured as follows:
* A red name indicates a TOR user
* An orange name indicates a user who has a prior ban on record
* A yellow name indicates they share an IP with another user
* A green name indicates they have a similar IP (first three blocks match) with another user

Below that list is an input field for Moderators to type in a player name.

At the bottom of the page are the following primary buttons (Moderators have access to all buttons above the line:

**Comment without action** - Use this to add info to the mod log.

**Clear/delete general chat** - Use this to clear all of general chat.

**Ban** - This permanently scrambles a user's password, rendering their account unusable.

**IP Timeout** - This IP bans a player for 18 hours without applying a normal ban which scrambles the password allowing for a softer punishment.

**Timeout** - This times out the user selected for 18 hours. Like the IP timeout but without restricting the users current IP address.

**Toggle player private-only** Turns a players account from  public to private or vice-versa and logs-out the selected user.

**Delete player cardback and log them out** - Use this for mildly inappropriate cardbacks.

**Delete game** - To use this, go into target game and copy the UID and paste in the player/game box. Use this to get rid of games that are cluttering the sidebar.

**Set general chat sticky** - creates a 'sticky' message that sticks to the top of general chat.  Can be used on broadcasts as well.  To remove a sticky, set sticky with a space in the comment box.

**Toggle: Disable account creation** - Turn on to disable account creation.

**Toggle: Disable ipbans including new account restrictions** - Turn on to disable ipbans including new account restrictions.

There is an input field so that Moderators can explain why they took this action that is logged, as well as who did it, and which action it was. Upon pressing submit with any of these buttons, the component refreshes and the checkboxes clear. 

In the upper left corner is a link to broadcast a message to all users (all games and generalchat).  Use this if there is a troll attack i.e. "please be careful when joining games with 0/0 players as we are having some trolls that we are attempting to deal with" or something like that.  Admins will be using this for patch/downtime alerts as well.

Mods will have a blue user name with a light red "(M)" after their name in userlist (and put on top regardless of win %) and game (observer only) and gen chat.

## Current reports panel UI details:
![modreport](https://user-images.githubusercontent.com/29495634/30305519-545143be-9741-11e7-9e89-3d994d124e08.png)

There is a yellow chat bubble button in the upper right corner.  If a player has made a report in a game, and no Moderators have clicked on the chat bubble, it will be glowing for all mods, even if they were not logged in.  After a Moderator has clicked on it, sending them to the reports page, it will no longer glow until a new report is made.

Clicking on the yellow chat bubble brings them to the reports panel detailing all reports made.

While in the report panel there is a toggle option to "check" that the report has been handled appropriately titled **Resolved**.  Feel free to make use of this feature (or use the discord report channel and appropriate emoji reactions) 

## Current Ban Procedure

**Here is the agreed upon banning procedure**

When you become aware of an issue of a user first go to the Moderation Log and search (using F3 key) their name to see if they have done something before.

See for yourself (whether in game or through screen shots) if the claims appear to be true.

Make sure you have the users attention and inform them that their behavior is bannable and that they need to shape up.

Make note of this both on the [Discord's private moderation chat](https://discord.gg/secrethitlerio) and in the Moderation Log on the site.

If this is a second offense give a stern warning and make second note.

If third time use the normal ban *ONLY*.

IP bans should be used *sparingly*, in cases of users making multiple new accounts and spamming with them, or any situation which makes sense for the user to not be allowed back on for 18 hours.

In certain situations one can understand that if the offense happens a second time then, a ban is in place. So take it case by case, as long as they receive the first warning.

However there are special situations that should be banned right away (as long as they are not in game, as to not ruin an on-going game; unless everyone in said game is okay with the ban) these situations can be found on this GitHub mod page under the ["Absolute No Tolerance For"](https://github.com/cozuya/secret-hitler/wiki/Moderation#absolutely-no-tolerance-for) section.  

## 🔰Editors

Editors are a tier above Moderators and therefore have more powers and overall influence.
Below are listed the extra powers Editors have:

**Set wins/losses** - Instead of a comment, put a number to set a players stats.  Please do not misuse this for fun.  *Too much.*

**Set R (rainbow) wins/losses** - Same with setting a user's wins/losses except this will set their rainbow games' wins/losses.

**Ban & IP ban player for: 18 hours/one week** - Does the ban action and then adds that player's IP to a list that is checked against whenever a player attempts to log in or make a new account.  This should only be used in extreme circumstances like serial griefing/trolling.

**Delete user** - Deletes the specific user, username, and password from database.  Should be used to restore/remake accounts.

**Delete/reset player profile** - As player profiles are stored separate from username and password, this deletes the specific user's profile.  Should be used to completely reset a player and/or clear all of a player's mark on the game.

**Reset server (double click)** - Resets the server. Use sparingly!

## Being an Active Moderator

In order the keep the role of Moderator, one must stay active. This involves investigating player reports, using the Moderation log, and taking part in moderator discussions on discord. If you appear to be inactive you are subject to having your role revoked.

This is to ensure all Moderators are actively helping the site and community, and to make room for those who wish to have the role of Moderator.

***

#### 📛Administrators (2): 
- 📛coz 
- 📛Stine 

### 🔰🌀 **TOTAL ACTIVE MODERATORS: (18)**  
- We only allow (at most) 20 active Moderators.

#### 🔰Editors (5): 
- 🔰cbell  
- 🔰Invidia
- 🔰jdudle3
- 🔰Max
- 🔰TheJustStopO

#### 🌀Moderators (13): 
- 🌀benjamin172
- 🌀cayseron
- 🌀dia
- 🌀Faaiz1999
- 🌀Hexicube
- 🌀littlebird
- 🌀mara717
- 🌀neffni
- 🌀Number5 
- 🌀Ophxlia 
- 🌀RavenCaps
- 🌀Tubadevil
- 🌀Yawner