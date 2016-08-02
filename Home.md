# API文档

## 注：
* [REST]表示接口为RESTful风格接口
* [AUTH]表示Header需要传Authorization
* 带*参数表示可选参数
* 示例：

<pre><code>Authorization:Bearer [token]</pre></code>

## 视频列表接口[REST][GET]

<pre><code>/video</pre></code>

参数：
* *tag : 标签sid
* *from : 关键词key标识
* *expand : relationVideos,tags

返回：
<pre><code>[
    {
        "sid":视频sid
        "title":视频title,
        "desc":视频desc
        "elapsedTime":视频更新时间描述,
        "video:{
            "sid":videoSid,
            "coverImg":{
                "width":缩略图宽度,
                "height":缩略图高度,
                "mime":image/jpeg,
                "md5":md5,
                "size":图片大小（单位b）
                "dynamic":是否动图，1是，0不是
                "sid":图片sid,
                "dotExt":图片后缀如.jpg
            },
            "length":视频时长,
            "width":视频宽度,
            "height":视频时长,
            "size":视频大小,
            "url":视频播放地址,
            "m3u8_url":m3u8地址,
            "site_url":源站点地址,
            "regexSetting:{ //说明详见：[视频说明](https://github.com/buzzerbeat/subo-apps/wiki/Micro-video-app#%E8%A7%86%E9%A2%91%E7%9A%84%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)
                "type":0为url播放，1为正则，2为json，3为其他,
                "site":源站点名,
                "app_req_url":app需要请求的url,
                "pattern":正则,
                "matches_index":对于正则类型，该值为正则的匹配的index,
                "headers":headers请求参数
            },
        },
        "countPlayed":视频播放次数,
        "countLike>":视频like次数,
        "countBury":视频踩数,
        "tags":[
            {
	        "sid":标签sid,
	        "name":标签名
            }
        ]
    },
    ...
]</pre></code>

## 收藏视频[POST][AUTH]

<pre><code>/video/fav</pre></code>

参数：
- sid : 资源sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</pre></code>

## 赞视频[POST][AUTH]

<pre><code>/video/like</pre></code>

参数:
- sid : 资源sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</pre></code>

## 我收藏的视频[GET][AUTH][REST]

<pre><code>/video/fav-list</pre></code>

参数：
*expand : relationVideos,tags

返回：
<pre><code>[
    {同/video接口数据项},
]</pre></code>

## 我喜欢的视频[GET][AUTH][REST]

<pre><code>/video/like-list</pre></code>

参数：
*expand : relationVideos,tags

返回：
<pre><code>[
    {同/video接口数据项},
]</pre></code>


## 标签列表[REST][GET]

<pre><code>/tag</pre></code>

参数：
* *expand : subTags

返回：
<pre><code>[
    {
        "sid":标签sid,
        "name":标签名,
        "subTags":[
            {
                "sid":标签sid,
                "name":"标签名"
            }
        ]
    },
]</pre></code>