###1. `getUserIp(url)` 

currently, we create an XRH GET request to https://api.ipify.org?format=json or http://ipinfo.io/json or http://myexternalip.com/json to obtain user's public IP address. 

###2. `onlineRegister(uuid, url)`

register user's uuid to GuanCloud platform when getting online, where uuid is [user_ip]_[random()]. 

###3. `offlineNotify(uuid, url)` 

notify user's uuid to GuanCloud platform before getting offline, where uuid is [user_ip]_[random()]. 

###4. `createLiveChannel`

```
createLiveChannel(channelName, outputSourceType, sourceList)
return channelId
```
parameter|type|describe
---------|----|--------
channelName|String|channel name
outputSourceType|String| Hls or Mpeg-dash


###5. `startLiveChannel(channelId)`
###5. `deleteLiveChannel()`

###6. `modifyLiveChannel(channelId, channelName)`

###7. `streamRecovery`

