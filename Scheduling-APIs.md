### `getUserIp(url)` 

currently, we create an XRH GET request to https://api.ipify.org?format=json or http://ipinfo.io/json or http://myexternalip.com/json to obtain user's public IP address. 

### `onlineRegister(uuid, url)`

register user's uuid to GuanCloud platform when getting online, where uuid is [user_ip]_[random()]. 

### `offlineNotify(uuid, url)` 

notify user's uuid to GuanCloud platform before getting offline, where uuid is [user_ip]_[random()]. 

-------------------------------------------------
## Live BroadCast API
[`describeLiveOnlineUsers`](#describeLiveOnlineUsers)
### `createLiveChannel`

```
createLiveChannel(uuid, channelName, outputSourceType, sourceList)
return channelId
```
#### Input params
parameter|type|describe
---------|----|--------
uuid | String | user id
channelName|String|channel name
outputSourceType|String| Hls or Mpeg-dash

#### Output params
parameter|type|describe
---------|----|--------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message
channelId | String | live channel id

### `deleteLiveChannel`
删除直播频道

#### Input params
parameter|type|describe
---------|----|--------
channelIds|Array|channel Ids

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message

### `startLiveChannel`
批量启用直播频道

#### Input params
parameter|type|describe
---------|----|--------
channelIds|Array|channel Ids

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message

### `stopLiveChannel`
批量停止直播频道

parameter|type|describe
---------|----|--------
channelIds|Array|channel Ids

### `describelLiveChannel`
查询直播频道详情

parameter|type|describe
---------|----|--------
channelId|String|channel Id

### `modifyLiveChannel`
修改直播频道

parameter|type|describe
---------|----|--------
channelName|String| channel name

### `describeLiveChannelList`
查询直播频道列表

parameter|type|describe
---------|----|--------
channelStatus|Number|channel status(e.g.,0, 1, 2)


### <a id="describeLiveOnlineUsers"></a>`describeLiveOnlineUsers`
查询直播频道当前并发收看数

parameter|type|describe
---------|----|--------
channelId|String|channel Id



