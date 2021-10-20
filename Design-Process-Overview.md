# Promotional Material
Here you can find a link to our poster, video and brochure about the concept:

Conference Poster - https://drive.google.com/file/d/10dgT-SOAE3h7BMJ3pkVGOI5l1K2nrVnE/view?usp=sharing

Brochure - https://drive.google.com/file/d/1Klk_HQ4eWvCPdKH1EgYAaDieLCa5XSKU/view?usp=sharing

Video - https://www.youtube.com/watch?v=-Yb7FOatvS4

# Prototype Link
Please click link to access our proof of concept through the Unreal Engine:

https://github.com/Virtual-World-Crunchers/GamingForThePeople

Instructions on how to run the prototype:

https://github.com/Virtual-World-Crunchers/GamingForThePeople/blob/main/README.md


# Summary
Every day, millions of individuals log in online to connect with friends and strangers around the world to play the games they enjoy. Multiplayer experiences and building a community within a game have become important parts of the industry, but what happens if the experience turns bad? 
Toxic behaviour and malicious players can cause immense damage to other player's experiences and the success of a game, potentially even harming an online game’s entire reputation. Given the many forms of toxicity evident in gaming, there can also be many ways of addressing the issue. In any case, we are looking at preventing or hindering the occurrence of toxic behaviour in order to help improve the overall gaming experience for players participating in team-based competitive gameplay. We have chosen to look at single-player multiplayer online games given that this environment is one subject to the most unwanted toxic behaviour as players are more likely to be strangers and not ganging up on others.
The proof of concept completed for this concept involves two functions: A Slow Mode and a Toxic Chat Notification. The Slow Mode involves the malicious player being given a timed delay to messages to give them time to cool down and the Toxic Chat Notification which alerts a player that another user considered their actions toxic.

# Design Process
## Research and Target User Interviews
Once we had established our domain space, we conducted research in the form of current user interviews and analysing journal articles to understand the design opportunity more. This through study established that nearly three quarters of online multiplayer games had experienced a form of toxicity during online multiplayer games in the form of game rage, doxing and swatting, hate speech and threatening and aggressive behaviour. Certain games, like League of Legends, was looked at more closely and long-term users of the game are not happy with the level of toxicity and how little has been done to help it. This initial research allowed our team to identify key issues, develop a series of questions for interviews to investigate deeper into the reasoning behind these actions and how much these behaviours affect other community members that dislike them.
The interviews conducted after our initial research allowed our team to gain further insights into users' view of what problems are still existent in online gaming communities. More specifically, we asked users questions about their experiences as solo players in multiplayer games and when playing with friends/guild members in multiplayer games and where toxic behaviour occurred the most. These interviews identified that there were more negative experiences aligned with players that play multiplayer games alone than with friends or guild members. As well as this, the users helped identify that the chat systems were the most common instance of toxic behaviours being performed and was the area that typically ruined a player's experience of a game they enjoy playing. This provided our team with a target area for our conceptual ideas.  Please click on this link to be taken to our more thorough results from our research:
--link--

## Design Guidelines
There are a few design guidelines to help with the success of potential solutions in this domain space. Firstly, the solution should look to constantly refine terminology and languages that associate with negative and toxic behaviours in video games. This is because as time goes on, new terminology to call players bad names emerges and to keep track of this, the solution should have ways to easily update its list of negative terms to moderate this behaviour. 
Secondly, the competitive nature of games can sometimes make players who are not as good or new get abused more than experienced players. To address this issue, there should be incorporation of social functions that allow players to share their negative experiences with other players and gain immediate support. 
Finally, current systems in video games, such as the reporting system, provide a way to track players who are consistently negative towards others. However, there is no meaningful way to immediately intervene with their behaviours, and at times require players to wait from 20-40 minutes before they can act against offenders. In a potential solution, there should be a method that intervenes immediately with offenders as gameplay is occurring in order to prevent these negative discussions from affecting other players.

## Conceptual Ideas
After detailed examination of our initial research, we come up with two potential ideas that could fulfil the design guidelines stated above:
* A third-party chat moderation system that utilises live game data to monitor in-game chat to intercept negative language within competitive games. If a player uses negative language in-game, the system will not allow the offender to send the message and provide a warning. Failure to comply with the warning would result in the player being unable to chat for the rest of the game. This would help reduce the amount of negative language that is spoken during games, allowing players to focus more on the game and allow games to be engaging and social rather than tedious to cope with.
* A computer attachment that tracks words inputted through the keyboard. If the series of letters inputted match with a word within a toxic terms database, the keyboard will lock the user from utilising chat. This is mainly to stop the after-game abuse that players tend to continuously bad mouth players after a game have finished by intervening with the physical controller of the offender.
These two ideas are both viable in our domain space due to their addressing the design implications stated previously and the potential implementations within current game spaces.

## Mood Board
Based on the research conducted, a mood board was created to summarise the research findings explained from left to right:

1.	Figure 1 (digital ethnography): a snapshot of a user’s perspective posted on Reddit, about toxicity within games. This is a common consensus shared by a number of gamers that the problem related to profanity within games isn’t the issue while the persistent presence of unsolicited critique is. 
2.	Figure 2 (existing systems): Figure 2 is a screenshot of existing methods that are used in, popular MOBA, Dota 2 to discourage toxicity through the prompts/tips that are presented to users while the game is paused.
3.	Figure 3 (existing systems): Chat rules that users have to acknowledge on streaming platform Twitch before being able to start chatting.
4.	Figure 4 (problem that currently exists): An example of toxicity that exists and supports the argument that it isn’t necessary for profanity to exist for it to be toxic.
5.	Figure 5 (example of a current method of managing toxicity): Chat is censored when restricted words are used.
6.	Figure 6 (digital ethnography): Viewpoint of an avid gamer on how toxicity within the community has discouraged them from continuing to play.
7.	Figure 7 (existing system): The use of slow mode is used to moderate chat typically in situations where there is a high volume of viewers to allow for the host to communicate to all the viewers.

![Mood Board](https://i.imgur.com/CJVNsbi.jpg)

## Design Requirements
From our information gathered, we were able to identify a set of requirements that our prototype would need to achieve to be successful in resolving the issues identified through our research. This includes the following functional requirements and user interface requirements. The functional requirements are:
1.	The potential solution needs a way to intervene with toxic behaviours immediately, rather than post-game reporting or Through immediately muting players. This was because some users from our interviews found existing methods ineffective in reducing toxicity within their games.
2.	The system needs to be able to understand what terminology is considered toxic when playing games online. This is because over time new terms and worlds are defined in the online gaming community, which means new ways of badmouthing other players will emerge and continue to attack community members.
3.	The system needs to involve more social functions to allow players to share experiences of bad behaviour in game and gain support for these issues.

The requirements for the User Interface requires a UX design that includes a minimalist chat box that is transparent and is not too intrusive. When toxic players send message, the victims will be given an option to mute that specific player. This will come in the form of a popup, which will notify the victims which player/s are being toxic and will consequently ask the victims whether they wish to turn on the toxic filter or leave it off. The popup will appear above the chat box, using the principle of proximity so that victims will know that the popup pertains to the chat system. No changes will be made to the chat contents if the victim does not wish to filter toxicity. But should they turn on the filter, their chat contents will be filtered so that all the messages from the perpetrator will be removed/muted. Note that this will only affect the victims who wish to turn on the filter. In addition, the toxic perpetrators will also be notified with a system message when a victim has activated the filter against them.
In summary:
* The system needs to be user friendliness
* Transparent elements are needed for the user interface
* The user interface must be minimalistic
* The system needs to notify both perpetrators and victims.

## Wireframes

## Testing of First Prototype
We found a gaming asset online that helped us simulate an online shooting game that can be used to test our slow chat mode and toxic chat notifications. Please click on this link to be taken to the Testing Page which discusses the Testing Plan, Results, Questionnaire and SUS evaluations.

# Project Allocation
The Project was allocated to each person evenly and everyone was great with helping others out. We used a Gantt Chart that had a list of specific tasks to be completed weekly up until the due date. The weekly due dates helped the group stay ahead of the workload and complete the prototype to the best ability. Each group member was assigned:
* Riley - Responsible for setting up testing sessions, conducting research, creation of poster promotional material and consistent updating of the GitHub wiki.
* Alison – Took Charge of the Chat Box System within our game asset and creating the slow mode within the chat, as well as conducting initial research, design guidelines, github creation and team documentation.
* Emily – Searched for Initial Research in the form of interviews, areas of social and mobile technology research, took charge of testing plan and testing sessions, helped with stand-up scripts, design process overview on github and brochures for promotional purposes. 
* Abraham – Researched journal articles, wireframes, mood board design and analysis, stand up presentations, oral pitch and promotional video
* Jiarui – Testing sessions, readme.md documentation on github, initial interviews for concept research
* Ethan – Design Requirements, Wireframes, Game Design and development, prototype creation within Unreal Engine, Kickstarted Video
