### `getUserIp(url)` 

currently, we create an XRH GET request to https://api.ipify.org?format=json or http://ipinfo.io/json or http://myexternalip.com/json to obtain user's public IP address. 

### `onlineRegister(uuid, url)`

register user's uuid to GuanCloud platform when getting online, where uuid is [user_ip]_[random()]. 

### `offlineNotify(uuid, url)` 

notify user's uuid to GuanCloud platform before getting offline, where uuid is [user_ip]_[random()]. 

-------------------------------------------------
## 直播API
### `createLiveChannel`

```
createLiveChannel(channelName, outputSourceType, sourceList)
return channelId
```
parameter|type|describe
---------|----|--------
channelName|String|channel name
outputSourceType|String| Hls or Mpeg-dash

### `deleteLiveChannel`
删除直播频道

parameter|type|describe
---------|----|--------
channelIds|Array|channel Ids

return|type|describe
-----|------|-------
code| Number | 200 or other values

### `startLiveChannel`
批量启用直播频道

parameter|type|describe
---------|----|--------
channelIds|Array|channel Ids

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


### `describeLiveOnlineUsers`
查询直播频道当前并发收看数

parameter|type|describe
---------|----|--------
channelId|String|channel Id



