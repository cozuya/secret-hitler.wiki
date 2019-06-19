![header](https://cdn.discordapp.com/attachments/335071937350860801/357617077881667584/hello1234.jpeg)  

***

# 💙Contribution Guidelines:

***Want to [contribute](https://github.com/cozuya/secret-hitler/blob/master/CONTRIBUTING.md) to this open source product?  Check out the github page and issues - any accepted [pull request](https://github.com/cozuya/secret-hitler/pulls) will get you a cool color for your name!***

>#### [List of the current Contributors](https://github.com/cozuya/secret-hitler/wiki/Contribution#list-of-the-current-contributors-1)
> #### [Blacklisted word fragments list](https://github.com/cozuya/secret-hitler/blob/master/iso/blacklistwords.js)
Let me know if you can think of obvious ones that need to be added here.  Patterns that match any of these cannot be used for usernames or game names. - coz

## **Contributing Guidelines**

Hello and thanks for considering contributing to this project. Any accepted PR will be rewarded with a special contributor status on the site and a special color!
If you're new to programming in general and want to get started, I would recommend the visual studio code editor (not visual studio) and I like my setup which
you can find here: https://github.com/cozuya/visual-studio-code-settings-and-snippets

I only have the following guidelines:

1. Before working on a feature, a) make sure its an open, not "suggested" issue on the github issue page and b) it is unassigned. If you start working on
	something non-trivial, ask in discord dev channel to have it assigned to you.

2. Your code should pass lint.

3. Your editor should use prettierjs.

4. Functions that either a) return a value or b) have arguments (non-anonymous/lambda) that aren't obvious i.e. not i/index/event should use JSDoc comments to explain the types and return types of that function.

5. If you make a feature, please commit to supporting it. If there's problems on an issue you've completed, please make sure you can take care of it.

## **Contributing to the Site**

### **Initial Code Installation/Development Steps:**

- Follow the step-by-step instructions more specifically detailed in the [Read Me](https://github.com/cozuya/secret-hitler/wiki/Read-Me).

### **Dev Helper Accounts:**

- In order to make games and test new features faster in them, we provide default Dev Helper accounts across the top of the /game page easily ready for use.

- Uther, Jaina, Rexxar, Malfurian, Thrall, Valeera, Anduin, aaa, bbb, ccc, ddd, eee, fff, ggg, hhh

- There is a yarn script you may run once `server` or `dev` yarn scripts are already running called `create-accounts` which will populate all of the helper accounts into the database.

```bash
yarn create-accounts
```

- This allows you to log in to an account in one click.

- To better use the Dev Helpers, you'll most likely need a browser extension such as Chrome's [SessionBox](https://chrome.google.com/webstore/detail/sessionbox-free-multi-log/megbklhjamjbcafknkgmokldgolkdfig?hl=en) to have multiple sessions on the same browser. 

- No, incognito will not work.

### **Assigning a Local Mod Account:**

In order to better test all functions of the site in a local development environment it is useful to assign an admin account.
This is done for you through the `secret-hitler/scripts/assignLocalMod.js` file courtesy of contributor Hexicube. 
After running the `create-accounts` script you will have the helper accounts populated into the database.
Running the next line below will then assign `Uther` to the `admin` staffRole to better test all site functions in testing.

```bash
yarn assign-local-mod
```

Upon seeing the end result in the terminal of `Assigned.` you will know it worked. Just refresh your localhost:8080 page at this point and then you will have a local mod to test additional functions of the site with in a development mode environment.

## **Contributing to the Wiki**

**To clone this wiki locally, run the following command line in your terminal:**

```bash
git clone https://github.com/cozuya/secret-hitler.wiki.git
```

*We appreciate any helpful contributions to help improve this wiki to be most useful to the Secret Hitler.io Community.*

## **Discord Development Channel and GitHub Issues Pages**

- As a contributor it is also recommended and encouraged to help participate in discussion of bugs, enhancements, and new community policies on the [discord development channel](https://discord.gg/secrethitlerio) as well as on the [GitHub issues page](https://github.com/cozuya/secret-hitler/issues).

## **Group Development Testing Server**

- In addition, the SH.IO Contributor team provides a live development server where potential pull requests of bug fixes and enhancements can be pushed to to test before updating the real site. We would love to have players come help us test these new features when applicable. The dev server site is identical to the local development environment you can set up on your own machine with the ability to test with others rather than on your own for increased collaborative discussions. Those who come to test can participate at https://secrethitlerdev.pw/ The choice is made available to either log in with one click as one of the dev helpers spread across the top or by making your own account. Contributors will announce in #development-contribution on Discord when we are seeking help to test here. Usually the dev server matches the most current version of the master on github as well as the current pull requests being tested for merge. If you have code you would like to see tested on the group dev server just reach out to the Contributors in the #development-contribution channel on discord. Specifically Vigasaurus or Spyro as they have direct access to quickly implement these changes there.

## **Contributor Role Recognition**
***Thank you to all 💙Contributors out there!!!***

- Once a successful pull request is merged into this open source code project, as thanks for contributing, the Admin provides special award role status on the Game Site, Discord, and here on GitHub.

### [Secret Hitler.io](https://secrethitler.io)

- On the game website when someone has contributed code to the open source project on GitHub, they get a special color.

### [Discord](https://discord.gg/secrethitlerio)

- On Discord, Contributors have their own private channel. Contributors are also provided 5 different color roles in addition to the default contributor color role already given after a successful contribution to the project on GitHub. Just ping an @🔰Editor when you decide which color is right for you.

   - @💙Contributor - Default Contributor
   - @💜Contributor - Purple 
   - @💗Contributor - Pink 
   - @💛Contributor - Yellow 
   - @💚Contributor - Green 
   - @🖤Contributor - Black  

### [GitHub](https://github.com/cozuya/secret-hitler)

- Meanwhile, back here on GitHub, you will notice a new tag next to your name anytime you post here on GitHub with the text: "Contributor". 

- This will help be evident of your prior experience in coding for the site.

## Collaborators

- Collaborators are given special increased access to GitHub functions such as merging Pull Requests into the master branch as well as editing the wiki directly within the application using the Editing mode.

- Collaborators are trusted by the 📛Owner to remain above reproach in their presence on the game site, discord, and on GitHub. 

- Collaborator is a role similar to 🔰Editor in that it will not be normally assigned to just any helpful player.        🌀Moderators and 💙Contributors are very respected for the work they do, however, I hold my Editors and Collaborators to much higher standards and the level of depth of trust and relationship between us must be great, as these roles have much more power than their alternatives. 

- Current Editors/Very Actively Dependable Contributors are the most likely to be asked to help collaborate on this Project on GitHub.

***
### List of the current Contributors

#### 📛Owner:
- 📛coz 

#### Collaborators (6):
- 🔰cbell
- 💙Hexicube
- 🔰jdudle3
- 🔰Max
- 💙nth
- 🌀💙Vigasaurus

#### 💙Contributors (34): 
- 💙ArtiePendrag
- 💙Auengun
- 💙Aurune
- 💙banc
- 💙boot
- 💙bot
- 💙conundrum 
- 💙DFinn 
- 💙goonbee
- 💙gw12346
- 💙Hexicube
- 💙Idrissa
- 💙Invidia
- 💙iounpaladin
- 💙jbasari
- 💙JerMej1s
- 💙JohnCena
- 🌀💙jules
- 💙LordVader
- 💙LoveOken
- 💙nth
- 💙OuchYouHitMe
- 💙PeeOnBus
- 💙Petey
- 💙Royal2000H
- 💙RPYoshi1
- 💙sethe
- 💙Spyro
- 💙Skyrra
- 💙straightleft
- 💙veggiemanz
- 🌀💙Vigasaurus
- 💙voldemort
- 💙Wi1son