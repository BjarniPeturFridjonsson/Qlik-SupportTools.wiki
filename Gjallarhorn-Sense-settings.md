The settings can use the proxy settings described elsewhere.

For running the sense offline with both monitors you can use this setting. https://github.com/BjarniPeturFridjonsson/Qlik-SupportTools/blob/master/Code/Tools/Gjallarhorn/Gjallarhorn/SettingsProdSenseOffline.xml

For posting notifications to a url you can use. 
https://github.com/BjarniPeturFridjonsson/Qlik-SupportTools/blob/master/Code/Tools/Gjallarhorn/Gjallarhorn/SettingsProdSense.xml

### Explanation

The Post notifier is the notifier to send notifications to a http endpoint and httpPost.alert.url is the url for the post.

`<node key="UsePostNotifyer" value="alert" />`

`<node key="httpPost.alert.url" value="https://proactive.qliktech.com/api/SenseStatistics"/>`


The offline notifier saves the notifications to a database. To activate use:

`<node key="UseDbNotifyer" value="alert" />`

Multiple notifiers can be active at the same time.
