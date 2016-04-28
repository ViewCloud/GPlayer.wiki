### `getUserIp(url)` 

currently, we create an XRH GET request to https://api.ipify.org?format=json or http://ipinfo.io/json or http://myexternalip.com/json to obtain user's public IP address. 

### `onlineRegister(uuid, url)`

register user's uuid to GuanCloud platform when getting online, where uuid is [user_ip]_[random()]. 

### `offlineNotify(uuid, url)` 

notify user's uuid to GuanCloud platform before getting offline, where uuid is [user_ip]_[random()]. 

-------------------------------------------------
## Live BroadCast API
1. [`createLiveChannel`](#createlivechannel)
2. [`deleteLiveChannel`](#deletelivechannel)
3. [`startLiveChannel`](#startlivechannel)
4. [`stopLiveChannel`](#stoplivechannel)
5. [`describelLiveChannel`](#describellivechannel)
6. [`modifyLiveChannel `](#modifylivechannel)
7. [`describeLiveChannelList `](#describelivechannellist)
8. [`describeLiveOnlineUsers`](#describeliveonlineusers)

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

#### Input params
parameter|type|describe
---------|----|--------
channelIds|Array|channel Ids

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message

### `describelLiveChannel`
查询直播频道详情

#### Input params
parameter|type|describe
---------|----|--------
channelId|String|channel Id

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message
channelInfo|Object|channel info

### `modifyLiveChannel`
修改直播频道

#### Input params
parameter|type|describe
---------|----|--------
channelName|String| channel name

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message

### `describeLiveChannelList`
查询直播频道列表

#### Input params
parameter|type|describe
---------|----|--------
channelStatus|Number|channel status(e.g.,0, 1, 2)

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message
channelsCount|Number|all channels count
channelList|Array|list of all channels

### `describeLiveOnlineUsers`
查询直播频道当前并发收看数

#### Input params
parameter|type|describe
---------|----|--------
channelId|String|channel Id

#### Output params
parameter|type|describe
-----|------|-------
code|Number|e.g. success: 200, fail: 401 501
message|String| success or fail message
usersCount|Number| users count


