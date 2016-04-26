### `getUserIp(url)` 

currently, we create an XRH GET request to https://api.ipify.org?format=json or http://ipinfo.io/json or http://myexternalip.com/json to obtain user's public IP address. 

### `onlineRegister(uuid, url)`

register user's uuid to GuanCloud platform when getting online, where uuid is [user_ip]_[random()]. 

### `offlineNotify(uuid, url)` 

notify user's uuid to GuanCloud platform before getting offline, where uuid is [user_ip]_[random()]. 

### `createLiveChannel`

```
createLiveChannel(channelName, outputSourceType, sourceList)

```
parameter|type|describe
---------|----|--------
channelName|String|channel name
outputSourceType|String| Hls or Mpeg-dash


### `deleteLiveChannel()`

### `modifyLiveChannel(channelId, channelName)`

