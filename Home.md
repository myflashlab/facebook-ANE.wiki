Facebook has millions of users worldwide and chances are very high that your app users have a Facebook account too. asking users to fill in a long registration signup form will make most of them off your app and you really don't want that. using social network SDKs will not only make your job easier as a developer, but it will also help your users sign in to your app faster. no form to fill in, no email verification steps. its fast, its secure and its so easy.

To be able to use Facebook SDK features in your app, you need to create a Facebook app in your Facebook developer console. and then you need to connect this Facebook app to your Adobe Air app. The below figure will give you an overall idea of how this connection will be made.

![s](https://www.myflashlabs.com/wp-content/uploads/2015/11/facebook-ane-workflow.jpg)

## What to expect from Facebook SDK ANE ##
* [Login/logout](https://github.com/myflashlab/facebook-ANE/wiki/02.-Authentication) – When you ask your users to login to your app via Facebook, you are actually asking for their permission to let your app access their information available on Facebook. depending on how your app works, you may ask for different permissions and they will see these requests. they may accept or reject them. in both cases, you will know their decision back in your app and you can adjust the logic of your app.

You should be very careful when asking for these permissions so ask only for those which are necessary for your app logic. even if you need super personal permissions, it’s generally a good idea not to scare your users off by asking them for those permissions too soon. give your users some time to get to know your app better. you can always ask for more permissions later when you really need them.

* [Share content in public](https://github.com/myflashlab/facebook-ANE/wiki/03.-Share-Dialog) – Facebook SDK ANE lets your app users to share URLs on their Facebook wall. For this feature to work, you won't need to login users although you can have more control over this feature if they are logged in.

* [Share content privately via the Messenger app](https://github.com/myflashlab/facebook-ANE/wiki/04.-Share-Messenger) - Facebook ANE can check if your user has the Messenger app installed or not. If yes, you can let them share content to their friends privatly using the Messenger app.

* [Send Game Requests](https://github.com/myflashlab/facebook-ANE/wiki/05.-Game-Requests) - Game requests give players a mechanism for inviting their friends to play a game. Requests are sent by a player to one or more friends, and always carry a call-to-action for the game. Recipients can be existing players or new players.

* [Graph API](https://github.com/myflashlab/facebook-ANE/wiki/06.-Graph) - Facebook SDK ANE gives you access to call [Graph API](https://developers.facebook.com/docs/graph-api/reference) and if you are logging in users into your app, you can request more information from the Graph. working with the Graph API can be very exciting but complex! depending on what permissions your users has granted your app, you can do things like knowing their friends, interests and their timeline. you can write on their walls directly or send messages. it all relies on your imagination!