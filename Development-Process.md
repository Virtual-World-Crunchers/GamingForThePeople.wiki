Before we could begin development, some time was spent learning how to use Unreal Engine and exploring the code and gameplay of the Shooter Game so that we could assess what the game already had for us to work with. It was found that it already had a chat system in place and would show a death message whenever a player or bot dies. We decided to leverage these for the toxic chat and its mitigation. The class ‘ToxicChatHUD’ was made to specifically house the toxic chat functions through which it was initialised in the game’s ShooterHUD class. The first step was to create a function that is called whenever a player or bot dies which would send a random toxic message from a set found in the toxic chat class to simulate a toxic player. 


## Slow Chat Feature

The development of the Slow Chat feature began with assigning the keyboard binding for toggling the Slow Chat. Originally, this was going to be triggered by a button on-screen. However, when it was realised that the player’s mouse is still bound to the gameplay even when the chat interface is activated, it was decided to be a keyboard trigger instead using ‘Alt+1’ as the keybinding so that it doesn’t interfere with the chat functionality. The development of the timer for the slow chat was the most problematic. At first, a Blueprint was used for the timer functionality which was a subclass of the ToxicChatHUD. Yet, whenever the Blueprint functions were called during gameplay, the game would crash with the error EXCEPTION_ACCESS_VIOLATION as shown in the following crash report.

![Crash Report with Access Violation Error](https://github.com/Virtual-World-Crunchers/GamingForThePeople/blob/main/VWC-Project/Prototype1/CrashReport.png)

Through much debugging with the timer functionality also being moved from the deleted Blueprint into the ToxicChatHUD class, it was found that the error was caused by the following line:
```shell
GetWorld()->GetTimerManager().SetTimer(SCTimerHandle, this, &UToxicChatHUD::UpdateSlowChatTimer, 1.0f, true, 1.0f);
```

This was generating the error because GetWorld was returning a null pointer that GetTimerManager was attempting to use to for a timer. Because the toxic chat class was an UObject class, it does not inherently know what world it’s in. However, this is not the case for the Actor class ShooterHUD that the ToxicChatHUD is initialised in. Thus, another function was made in ToxicChatHUD to store the GetWorld() pointer from ShooterHUD in a variable called 'world', which turned the line above into:

```shell
world->GetTimerManager().SetTimer(SCTimerHandle, this, &UToxicChatHUD::UpdateSlowChatTimer, 1.0f, true, 1.0f);
```

Any reference to GetWorld() was also replaced by the world variable in the class. This resolved the access violation error. Hence, another timer was then made for the toxic messages from the bots as well. Although the status of whether or not the timer is running for the bots does not show in the chat like it does for the player, it is obvious that the slow chat timer for the bots does disable their ability to send toxic messages for a period of time. The time set for the slow chat was originally at 10 seconds. However, this time was deemed too short of a delay for the toxic chat as we wanted to give more time for players to diffuse before sending another message. Thus the time was changed to 20 seconds.

![Slow Chat timer triggered by user](https://github.com/Virtual-World-Crunchers/GamingForThePeople/blob/main/VWC-Project/Prototype1/SlowChatTimer.png)

One problem that was noticed in the chat interface was that sometimes the user will be unable to use keyboard input. Unfortunately, given the complexity of the code already in the game, it could not be yet determined what action causes this behaviour occurs nor where in the code that triggers the behaviour. However, in future development this will be investigated more thoroughly to determine a solution to the problem.

## Toxicity Notification

To complement the slow chat system, a notification system about the specific players engaging in toxic behaviour was also implemented. As for now, only the notification part is fully complete, other aspects such as muting specific players are taken into consideration for future improvements of this prototype.

The toxic notification feature is made using both blueprints and C++ code. Initially, the main game HUD code was already present in the sample project used, which meant that a new C++ class was only needed for the notification widget. Then, two blueprints were created, one inherited from parent class "ShooterHUD", while the other inherited from "NotificationWidget". A field "TXT" was then created and bound to the notification widget blueprint, so that any text parsed through to NotificationWidget class could be displayed on the blueprint widget.

![](https://i.ibb.co/mh7qWcM/wefngog33.jpg)
![](https://i.ibb.co/BnLskWJ/blueprint435.jpg)

ShooterHUD was then modified to include the NotificationWidget class, which allowed it to use all the UFUNCTIONs within the class. This means that the Strings from the death messages within ShooterHUD were able to be parsed into the UFUNCTIONs within the NotificationWidget class after they were called. Which allowed for the notification blueprint to update text to show the name of the player engaging in toxic behaviour.
![](https://i.ibb.co/7k7H3J6/2323534543.jpg)
![](https://i.ibb.co/HGZ2FJY/notifications.jpg)