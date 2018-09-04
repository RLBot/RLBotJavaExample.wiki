### About

The RLBot framework helps people create bots for use in Rocket League's offline modes, just for fun. It provides values from the game like car and ball position, and carries back button presses. RLBot works for up to 10 bots.

- [Main website](http://www.rlbot.org/)

### Development Environment

[IntelliJ](https://www.jetbrains.com/idea/) is the recommended code editor. See [[IntelliJ-Setup]] for instructions on setting up the project.

### Documentation

 - [Input and output data](https://github.com/RLBot/RLBotJavaExample/wiki/Input-and-Output-Data)
 - [Accessing ball path predictions](https://github.com/RLBot/RLBotJavaExample/wiki/Ball-Path-Prediction)
 - [Manipulating game state](https://github.com/RLBot/RLBotJavaExample/wiki/Manipulating-Game-State)
 - [Central wiki with info that's not Java-specific](https://github.com/RLBot/RLBot/wiki)

### Community
- [Discord server](https://discord.gg/q9pbsWz)
- [Subreddit](https://www.reddit.com/r/RocketLeagueBots/)

### Tournament Submissions

The gradle target `distZip` will create a zip file that's good for tournament submissions. If you have IntelliJ set up according to [[IntelliJ-Setup]], you can find `distZip` in the Gradle tool window in the "distribution" folder, and just double click it. Otherwise you can run `.\gradlew.bat distZip` from command line.

The zip will have all your compiled java code and any additional dependencies that you specified in `build.gradle`. You can also specify additional files to put in the zip by modifying [build.gradle](https://github.com/RLBot/RLBotJavaExample/blob/13ca7bc07c26c269d7d42354463cab798ddd8477/build.gradle#L71-L82). When you do that, you will be able to [access the file from Java at runtime](https://github.com/RLBot/RLBotJavaExample/blob/15e192dbcfde2cd5a1409b32cc755c247aee0869/src/main/java/rlbot/util/PortReader.java#L12) when running from your tournament zip.

You can find the zip in the build/distributions folder. Extract it somewhere and look in the bin folder for a batch file. It should work identically to run-bot.bat. 

It would be smart to test your zip before you submit to the tournament. If you modify your rlbot.cfg to point to the bot config in your extracted zip folder, and run the java part of your bot from the batch file in the extracted zip's bin folder, that should be an adequate test.