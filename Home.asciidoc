# **功能简介**
此aar包是基于小鱼视频进行的二次封装，目的为减少项目的集成成本，仅通过一些配置，即可完成制定的小鱼视频相关功能。aar非稳定版本，如使用中存在异常请联系。

# **接入说明**
## app中build.gradle 相关配置
ndk配置：小鱼sdk 只支持 armv7
`ndk {`
    `// 设置支持的SO库架构`
    `abiFilters 'armeabi-v7a'`
`}`

## 引入aar, 需加入声明，将aar包放置libs中
`repositories {`
    `flatDir {`
        `dirs 'libs'`
    `}`
`}`


## 初始化
Application中注册，可异步，application 不能为空，meetingRoomId，meetingRoomName可为空，可在使用之前单独赋值。
`XyLinkUtil.getInstance().initXyLink(Application application, String meetingRoomId,String meetingRoomName)`
> meetingRoomId 用于标识唯一用户，一般为长度 50 个字符以内的字母+纯数字组合 
> meetingRoomName 视频会议过程中的名字

## 使用方式
1、调用加入会议页面
`XyLinkUtil.getInstance().gotoJoinMeetingActivity(Activity activity)`
`XyLinkUtil.getInstance().gotoJoinMeetingActivity(Activity activity,boolean openVideo,boolean openAudio)`
> openVideo 默认是否打开视频 true：打开 false：关闭 
> openAudio 默认是否打开语音 true：打开 false：关闭 

2、调用拨号页面
`XyLinkUtil.getInstance().gotoCallActivity(Context context,String callNum,boolean openVideo,boolean openAudio)`
callNum 云会议室号码或终端号码
openVideo 默认是否打开视频 true：打开 false：关闭
openAudio 默认是否打开语音 true：打开 false：关闭 
