
独立繁星 Http 接口整理

这个文档统计了所有独立繁星的 http 请求url地址，但是不涉及 post 参数的统计和格式。

引导页 GuideActivity

无相关 URL 

启动页 SplashActivity

自动登录的接口

- 酷狗帐号登录：http://login.user.kugou.com/v1/login_by_pwd
- 第三方登录：http://login.user.kugou.com/v1/login_by_openplat
- 手机号登录：http://login.user.kugou.com/v1/login_by_token
- 获取繁星用户信息：http://mo.fanxing.com/mfx/user/getUserInfo

闪屏广告

- 获取闪屏广告列表：http://mo.fanxing.com/mfx/cdn/start/page_infos

Application 类 FxApplication

- 繁星上报日志开关：http://mo.fanxing.com/mfx/user/switchState

首页相关 MainFrameActivity

- 消息中心：http://mo.fanxing.com/mfx/user/messageCenter
- 初始化接口：http://mo.fanxing.com/mfx/cdn/room/getInitConfig
- ACK 配置获取接口：http://mo.fanxing.com/mfx/cdn/ack/plist
- pv，uv上报：http://mo.fanxing.com/mfx/report/pvuv
- 获取繁星推送配置接口：http://mo.fanxing.com/mfx/cdn/push/config
- 首页顶部红点：http://mo.fanxing.com/mfx/focus/anchors
- 发现页（首页分页数据请求接口）：http://mo.fanxing.com/mfx/cdn/room/live_list_by_group/v01
- 首页关注列表：http://mo.fanxing.com/mfx/focus/followListForIndex
- 首页 banner：http://mo.fanxing.com/mfx/cdn/room/banner_index
- 获取文字链配置信息：http://mo.fanxing.com/mfx/cdn/room/writtenChains
- 获取同城数据：http://mo.fanxing.com/mfx/rank/cdn/room/cityLbs_v2
- 版本升级校验地址：http://mo.fanxing.com/mfx/cdn/version/upgrade_check
- 听歌识曲默认地址（获取主播当前歌曲接口）：http://song.fanxing.kugou.com/mobilesong

同城TAB

- 获取同城数据：http://mo.fanxing.com/mfx/rank/cdn/room/cityLbs_v2

直播间

- 视频流秒看地址：http://fanxing.kugou.com/CServices

URL

- 获取证件地址：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/realNameAuthen/getIdentityTypeList
- 获取开播地址：http://mo.fanxing.com/mfx/mps/mobileLive/realNameAuthen/getPlayStatus
- 其它认证：http://mo.fanxing.com/mfx/mps/mobileLive/realNameAuthen/otherAuthen
- 自助认证：http://mo.fanxing.com/mfx/mps/mobileLive/realNameAuthen/selfAuthen
- 获取地区列表：http://mo.fanxing.com/mfx/cdn/area/get_area_list
- 获取直播分类类型： http://mo.fanxing.com/mfx/cdn/room/getclassify/v01
- IP定位和热门省份： http://mo.fanxing.com/mfx/area/get_hot_area_list
- 获取管理主播的列表： http://mo.fanxing.com/mfx/room/getManagingRoomList
- 获取 我关注的、管理的、看过的主播列表接口： http://mo.fanxing.com/mfx/room/roomListAboutMe

- 获取 管理的、看过的主播列表接口： http://mo.fanxing.com/mfx/room/roomListAboutMe/v01
- 批量获取房间信息(无需登录)接口： http://mo.fanxing.com/mfx/room/roomListByIds
- 手机直播同城城市列表接口地址： http://mo.fanxing.com/mfx/mps/cdn/mobileLive/city/getProvinceAllCityList
- 同城城市列表： http://mo.fanxing.com/mfx/logic/cdn/config/getProvinceCityList
- 同城艺人获取： http://mo.fanxing.com/mfx/rank/cdn/room/cityLbs
- 获取正在唱列表： http://mo.fanxing.com/mfx/cdn/room/songList
- 发现页面： http://mo.fanxing.com/mfx/cdn/room/live_list_by_group/v02
- 获取发现页面MV列表： http://mo.fanxing.com/mfx/rank/cdn/mv/getMvShowList
- 获取发现页面排行榜列表： http://mo.fanxing.com/mfx/cdn/chart/getStarRegalList

-  发现页面类别获取接口：http://mo.fanxing.com/mfx/cdn/discover/getclassify
- 发现页面获取led： http://mo.fanxing.com/mfx/cdn/discover/led
- 酷狗VIp任务查询： http://mo.fanxing.com/mfx/task/taskKugouVip
- 获取随机热门推荐TOP100的某个房间信息： http://mo.fanxing.com/mfx/room/randomRoomLive
- 领取kugouvip接口： http://mo.fanxing.com/mfx/task/receiveKugouVip
-  成为星粉：http://mo.fanxing.com/mfx/room/becomeStarfan
- 购买或续费加速器： http://mo.fanxing.com/mfx/room/buySpeeder
- 获取首页功能区分类入口数据： http://mo.fanxing.com/mfx/cdn/index/getclassify
- 偶遇进房（用户）： http://mo.fanxing.com/mfx/logic/room/getChanceRoomInfo
-  播前rank名星粉集合（可用于 直播间星粉榜单）：http://mo.fanxing.com/mfx/cdn/room/getStarfansRankByStarKugouId
-  获取我关注的主播正在直播中的数量：http://mo.fanxing.com/mfx/focus/liveCount
- 获取首直播页数据： http://mo.fanxing.com/mfx/cdn/room/livehall_index
-  获取首直播页数据：http://mo.fanxing.com/mfx/cdn/room/livehall_index/v04
- 获取首直播页数据： http://mo.fanxing.com/mfx/cdn/room/livehall_index/v03
- 获取首直播页数据： http://mo.fanxing.com/mfx/cdn/room/livehall_index/v02
-  获取首直播页数据：http://mo.fanxing.com/mfx/cdn/room/livehall_index/v01
- 随便看看： http://mo.fanxing.com/mfx/room/randomRoom
- 注册后推荐艺人：http://mo.fanxing.com/mfx/cdn/focus/live/recommend
- 星粉贡献详情：http://mo.fanxing.com/mfx/room/getStarfansInfo
- 发送广播：http://mo.fanxing.com/mfx/room/broadcast
- 解除禁言接口：http://mo.fanxing.com/mfx/room/cancel_ban
- 获取同城在线直播：http://mo.fanxing.com/mfx/rank/cdn/room/cityLbs
- 领取每日奖励：http://mo.fanxing.com/mfx/task/daily_awards
- 获取任务通知开关状态：http://mo.fanxing.com/mfx/task/notice_switch_state
- 任务列表：http://mo.fanxing.com/mfx/task/daily_list
- 任务通知开关：http://mo.fanxing.com/mfx/task/notice_switch
- 内嵌功能列表：http://mo.fanxing.com/mfx/cdn/embed/list
- 进入房间：http://mo.fanxing.com/mfx/room/enterRoom
- 飞屏：http://mo.fanxing.com/mfx/room/flyScreen
- 禁言/踢人接口：http://mo.fanxing.com/mfx/room/ban_player
- 游戏列表：http://mo.fanxing.com/mfx/logic/cdn/discover/getGameList
- 根据礼物id查询仓库礼物：http://mo.fanxing.com/mfx/logic/cdn/gift/storage/getGift
- 获取全站礼物资源：http://mo.fanxing.com/mfx/cdn/gift/mGiftRes
- 根据主页房间类型随机获取少于500人的房间号)：http://mo.fanxing.com/mfx/room/getRandomRoomId
- 获取任务列表：http://mo.fanxing.com/mfx/cdn/discover/getTaskList
- 获取直播间礼物列表：http://mo.fanxing.com/mfx/cdn/gift/giftList
- 获取直播间礼物列表：http://mo.fanxing.com/mfx/cdn/gift/giftList/v02
- 获取直播间礼物列表：http://mo.fanxing.com/mfx/cdn/gift/giftList/v03
- 获取直播间礼物列表：http://mo.fanxing.com/mfx/cdn/gift/giftList/v02
- 个人仓库礼物列表：http://mo.fanxing.com/mfx/gift/personalStorage
- 守护列表：http://mo.fanxing.com/mfx/cdn/user/getGuardList
- 获取游客信息：http://mo.fanxing.com/mfx/room/guestInfo
- 游客获取房间信息：http://mo.fanxing.com/mfx/room/getGuestRoomInfo
- 手机直播间状态：http://mo.fanxing.com/mfx/mps/cdn/mobile/rank/getStarStatus
-  座驾列表：http://mo.fanxing.com/mfx/cdn/room/getRoomMountList
- 订阅或者取消开播：http://mo.fanxing.com/mfx/focus/doNotice
- 幸运礼物抽奖：http://mo.fanxing.com/mfx/gift/openLuckyBox
- 私聊接口：http://mo.fanxing.com/mfx/private/chat
- 抢星币：http://mo.fanxing.com/mfx/gift/happyFeeCoin
- 获取点歌券状态：http://mo.fanxing.com/mfx/song/cardStatus
- 房间活动：http://mo.fanxing.com/mfx/cdn/room/getRoomActReqUrl
- 获取进房房间信息：http://mo.fanxing.com/mfx/cdn/room/getEnterRoomInfo
- 房间粉丝列表接口：http://mo.fanxing.com/mfx/cdn/room/getRoomFansList
- 本场动态接口：http://mo.fanxing.com/mfx/cdn/gift/roomLive
- 获取30天榜单：http://mo.fanxing.com/mfx/logic/cdn/room/getRoomHangActReqUrl
- 推荐进房的信息(新)：http://mo.fanxing.com/mfx/logic/room/getRecommendRoomInfo
- 获取房间信息：http://mo.fanxing.com/mfx/room/getRoomInfo
- 获取进房socket信息：http://mo.fanxing.com/mfx/room/getSocketInfo
- 同步用户在房间的星星信息接口：http://mo.fanxing.com/mfx/gift/roomStarInfo
- 获取直播间状态：http://mo.fanxing.com/mfx/cdn/room/status
- 进房获取视频流地址接口：http://common.fx67.fxwork.kugou.com/CServices/1/version/live/liveService/getLiveInfo/json/roomId/1/
- 获取用户主播关系：http://mo.fanxing.com/mfx/room/getUserStarRel
- 请求房间座位列表：http://mo.fanxing.com/mfx/interview/seatList
- 请求抢座：http://mo.fanxing.com/mfx/interview/robSeat
- 送礼物接口：http://mo.fanxing.com/mfx/gift/sendMoneyGift
- 送仓库礼物接口：http://mo.fanxing.com/mfx/gift/sendStorageGift
- 摇一摇配置：http://mo.fanxing.com/mfx/logic/cdn/shake/getConfig
- 摇一摇抽奖接口：http://mo.fanxing.com/mfx/logic/shake/getMyShakeLottery
- 摇一摇次数：http://mo.fanxing.com/mfx/logic/shake/getMyShakeInfo
- 听歌识曲URL：http://song.fanxing.kugou.com/mobilesong
- 获取艺人卡片：http://mo.fanxing.com/mfx/cdn/room/getStarCard
- 房间观众数量接口：http://mo.fanxing.com/mfx/cdn/room/viewer_num_count
- 房间观众列表：http://mo.fanxing.com/mfx/cdn/room/viewer_list
- 获取房间登录游客数：http://mo.fanxing.com/mfx/cdn/room/viewers
- 游客进入房间：http://mo.fanxing.com/mfx/cdn/room/enterRoom
- 周星动态说明：http://mo.fanxing.com/mfx/cdn/gift/getWeekStarIntro
- 周星礼物：http://mo.fanxing.com/mfx/cdn/user/getWeekStar
- 繁星日志上报开关获取接口：http://mo.fanxing.com/mfx/user/switchState
- 繁星日志上报 上传协议：http://mo.fanxing.com/mfx/upload/fileUpload
- 繁星日志上报 上传位置进度查询：http://mo.fanxing.com/mfx/upload/uploadPosition
- 伴奏搜索接口：http://chorussearch.kugou.com/chorus_search
- 歌词搜索接口(酷狗唱逻辑)：http://lyrics.kugou.com/search
- 爱演下载歌词：http://lyrics.kugou.com/aiyan
- 请求搜索提示：http://songsearch.kugou.com/song_search_v2
- 获取宝箱列表：http://mo.fanxing.com/mfx/logic/cdn/luckbox/box_list_V2
- 获取宝箱列表：http://mo.fanxing.com/mfx/cdn/luckbox/box_list
- 砸宝箱：http://mo.fanxing.com/mfx/luckbox/exploreBox
- 砸宝箱：http://mo.fanxing.com/mfx/logic/luckbox/newExploreBox
- 新增留言：http://mo.fanxing.com/mfx/user/addMessage
- 删除留言：http://mo.fanxing.com/mfx/user/delMessage
- 意见反馈：http://mo.fanxing.com/mfx/setting/suggest
- 我的粉丝列表：http://mo.fanxing.com/mfx/user/getFansList
- 我关注的普通用户列表：http://mo.fanxing.com/mfx/focus/normalFollowList
- 获取个人关注列表(艺人和好友)：http://mo.fanxing.com/mfx/user/get_follow_list
- 分页获取他人留言列表：http://mo.fanxing.com/mfx/cdn/user/getOtherMessage4Page
- 分页获取自己留言列表：http://mo.fanxing.com/mfx/user/getMyMessage4Page
- 星卡领取礼物：http://mo.fanxing.com/mfx/user/getCardGift
- 获取星卡信息列表：http://mo.fanxing.com/mfx/cdn/user/getStarCardInfo
-  VIP列表：http://mo.fanxing.com/mfx/cdn/user/getVipInfo
- 消息中心：http://mo.fanxing.com/mfx/user/messageCenter
- 开通星卡 ：http://mo.fanxing.com/mfx/user/openStarCard
- 开通VIP ：http://mo.fanxing.com/mfx/user/openVip
- 举报普通直播间主播：http://mo.fanxing.com/mfx/room/reportStar
- 举报移动直播间主播：http://mo.fanxing.com/mfx/mps/room/reportMobileStar
- 版本升级校验地址：http://mo.fanxing.com/mfx/cdn/version/upgrade_check
-  设置隐身：http://mo.fanxing.com/mfx/user/setCloaking
- 添加标签：http://mo.fanxing.com/mfx/mps/mobileLive/addLabel
- 添加预设歌单：http://mo.fanxing.com/mfx/mps/song/moveAddSong
- 批量关注/批量取消关注用户：http://mo.fanxing.com/mfx/mps/mobileLive/doBatchFollow
- 查询关注状态：http://mo.fanxing.com/mfx/mps/mobileLive/isFollow
- 删除预设歌单：http://mo.fanxing.com/mfx/mps/song/moveDelSong
- 观众端登录用户进房接口：http://mo.fanxing.com/mfx/mps/mobileLive/enterroom
- 观众端登录游客进房接口：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/enterroom
- 关注/取消关注用户：http://mo.fanxing.com/mfx/mps/mobileLive/doFollow
- 移动直播获取用户星币数：http://mo.fanxing.com/mfx/mps/mobileLive/getUserCoinCount
- 查询聊天等级限制：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getChatLimit
-  根据标签获取分类主播列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getClassifyList
- 获取进房房间信息：http://mo.fanxing.com/mfx/mps/cdn/room/getEnterRoomInfo
- 移动直播热门话题：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/label/getHotLabel
- 主播结束详情：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getEndLiveInfo
- 获取手机直播榜单：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getLiveRanking
- 获取榜单用户信息：http://mo.fanxing.com/mfx/mps/mobileLive/getLiveRankingUserInfo
- 根据标签获取移动直播房间列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getLiveRoomsByLabel
- 开播时获取我的热门标签列表：http://mo.fanxing.com/mfx/mps/mobileLive/myHotLabels
- 开播时获取我的其它标签列表：http://mo.fanxing.com/mfx/mps/mobileLive/myLabels
- 获取房间活动信息：http://mo.fanxing.com/mfx/mps/cdn/room/getRoomActReqUrl
- 获取进房socket信息：http://mo.fanxing.com/mfx/mps/room/getSocketInfo
- 获取用户连接socket服务器参数：http://mo.fanxing.com/mfx/mps/mobileLive/socketinfo
- 移动直播获取当前点歌信息：http://mo.fanxing.com/mfx/mps/cdn/song/moveSingingInfo
- 获取星光值：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getLiveLastestEventInfo
- 移动直播建议话题：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/label/getSuggestLabel
- 获取用户星星数：http://mo.fanxing.com/mfx/mps/showLive/statGiftstarNum
- 获取用户主播关系：http://mo.fanxing.com/mfx/mps/room/getUserStarRel
-  移动直播获取礼物列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/giftList
- 移动直播获取礼物列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/giftList/v01
- 移动直播主播处理点歌请求：http://mo.fanxing.com/mfx/mps/song/moveDealPlayRequest
- 获取用户邀请次数：http://mo.fanxing.com/mfx/mps/cdn/room/getInviteInfo
- 通过繁星id查询用户是否是主播：http://mo.fanxing.com/mfx/cdn/mobileLive/isMobileStarByFxId
- 查询用户是否是主播：http://mo.fanxing.com/mfx/mps/mobileLive/isMobileStar
- 查询用户是否是管理员：http://mo.fanxing.com/mfx/mps/mobileLive/isRoomManager
- 主播/管理员踢人：http://mo.fanxing.com/mfx/mps/mobileLive/kickPerson
- 移动直播房间接口说明：http://mo.fanxing.com/mfx/mps/mobileLive/allbegin
- 验证歌曲是否添加预设歌单：http://mo.fanxing.com/mfx/mps/song/movePresetedStatus
- 直播大厅列表红人分类：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/livehall_index
- 获取移动直播首页的各个标签：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getHomePageClassify
- 获取热门标签：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getHotLabels
- 直播列表：http://mo.fanxing.com/mfx/mps/cdn/livePredic/mobileLiveStarTypeList
- 直播列表(第二版)：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/mobileLiveStarList
- 获取其他标签：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getOtherLabels
- 主播获取主播预设歌单：http://mo.fanxing.com/mfx/mps/song/moveStartPreseted
- 移动直播人气榜列表：http://mo.fanxing.com/mfx/mps/cdn/mobile/rank/getPopList
- 移动直播富豪榜列表：http://mo.fanxing.com/mfx/mps/cdn/mobile/rank/getRichList
- 移动直播点播榜列表：http://mo.fanxing.com/mfx/mps/cdn/mobile/rank/getSongList
- 移动直播明星榜列表：http://mo.fanxing.com/mfx/mps/cdn/mobile/rank/getStarList
- 获取手机直播排行榜各个榜单前3名：http://mo.fanxing.com/mfx/mps/cdn/mobile/rank/getRankList
- 直播列表中的推荐列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getRecommendList
- 直播列表更多红人：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getLiveStarVipList
- 用户请求点播歌曲：http://mo.fanxing.com/mfx/mps/song/moveRequestPlaySong
- 点播歌曲搜索：http://mo.fanxing.com/mfx/mps/song/moveSearchSong
- 主播的播放歌单(观众端已点歌曲)：http://mo.fanxing.com/mfx/mps/cdn/song/moveGetSingingListAudience
- 主播预设歌单：http://mo.fanxing.com/mfx/mps/cdn/song/movePreseted
-  查询我的开播时长列表：http://mo.fanxing.com/mfx/mps/mobileLive/myLiveTimeList
-  查询我的开播时长：http://mo.fanxing.com/mfx/mps/mobileLive/myLiveTime
- 移动直播送礼：http://mo.fanxing.com/mfx/mps/mobileLive/sendGift
- 提交审核信息：http://mo.fanxing.com/mfx/mps/mobileLive/uploadVerifyInfo
-  提交审核信息V2：http://mo.fanxing.com/mfx/mps/mobileLive/uploadVerifyInfo_v2
- 用户举报：http://mo.fanxing.com/mfx/mps/mobileLive/reportUser
- 通知后端用户分享事件：http://mo.fanxing.com/mfx/mps/cdn/room/notifyInviteEvent
- 移动直播主播上报点歌歌唱状态：http://mo.fanxing.com/mfx/mps/song/moveCurrSign
- 获取30天榜单：http://mo.fanxing.com/mfx/logic/cdn/room/getRoomHangActReqUrl
- 移动直播送礼：http://mo.fanxing.com/mfx/mps/mobileLive/sendAlbumGift
-  用户送星星：http://mo.fanxing.com/mfx/mps/showLive/sendGiftstar
- 设置取消设置管理员：http://mo.fanxing.com/mfx/mps/mobileLive/doRoomManager
- 设置聊天等级限制：http://mo.fanxing.com/mfx/mps/mobileLive/setChatLimit
- 主播端分享断流通知：http://mo.fanxing.com/mfx/mps/mobileLive/shareBroadcast
- 获得全部歌手列表：http://mo.fanxing.com/mfx/mps/cdn/sortedSingerList
- 获得热门歌手列表：http://mo.fanxing.com/mfx/mps/cdn/all_hot_singer_list
- 获得伴奏搜索：http://accsongsearch.kugou.com/accsong_search_v2
- 获得伴奏搜索提示：http://searchtip.kugou.com/getSearchTip
- 获得排序的歌手分类：http://mo.fanxing.com/mfx/mps/cdn/sortedSingerTypeList
- 获得指定歌手的歌曲：http://mo.fanxing.com/mfx/mps/cdn/singer
- 主播的播放歌单(主播端乐库_观众点歌)：http://mo.fanxing.com/mfx/mps/song/moveGetSingingListAuchor
- 获得热门歌曲：http://mo.fanxing.com/mfx/mps/cdn/song_new_hundred
- 主播停播：http://mo.fanxing.com/mfx/mps/mobileLive/stop
- 获取用户资料：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/userinfo
- 直播间观众列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getRoomViewerList
- 购买座驾：http://mo.fanxing.com/mfx/gift/buyMount
- 座驾列表：http://mo.fanxing.com/mfx/cdn/gift/mount
- 我的坐骑列表：http://mo.fanxing.com/mfx/gift/myMount
- 评论：http://mo.fanxing.com/mfx/logic/mv/addComment
- 查询用户是否已经点赞MV：http://mo.fanxing.com/mfx/logic/mv/praiseStatus
- 批量查询评论支持状态：http://mo.fanxing.com/mfx/logic/cdn/mv/supportStatus
- 删除艺人mv作品：http://mo.fanxing.com/mfx/logic/mv/del
- 按播放时间段查询评论列表：http://mo.fanxing.com/mfx/rank/cdn/mv/commentListByPlayTime
- 评论列表：http://mo.fanxing.com/mfx/rank//cdn/mv/commentList
- 获取可见的MV标签列表：http://mo.fanxing.com/mfx/logic/cdn/mv/getAvailableLabel
- MV播放页-MV详情：http://mo.fanxing.com/mfx/rank/cdn/mv/details
- MV有效播放次数统计接口：http://mo.fanxing.com/mfx/logic/mv/mvPlayStatis
- 点赞：http://mo.fanxing.com/mfx/logic/mv/praise
- 获取视频文件链接：http://mo.fanxing.com/mfx/logic/mv/queryVideoInfo
- 查询艺人的最新一条正在录制的MV视频：http://mo.fanxing.com/mfx/logic/mv/queryStarNewestShot
- 查询点拍MV状态：http://mo.fanxing.com/mfx/logic/mv/queryMvStatus
- 保存mv：http://mo.fanxing.com/mfx/logic/mv/saveMv
- MV分享成功渠道统计接口：http://mo.fanxing.com/mfx/logic/mv/mvShareStatis
- MV结束录制接口：http://mo.fanxing.com/mfx/logic/mv/stopRecordMv
- 支持评论：http://mo.fanxing.com/mfx/logic/mv/supportComment
- 获取艺人MV作品列表：http://mo.fanxing.com/mfx/rank/cdn/mv/getOthersMvList
- MV播放次数统计，播放即统计：http://mo.fanxing.com/mfx/logic/mv/mvTriggerPlayStatis
- 获取用户MV作品列表：http://mo.fanxing.com/mfx/rank/mv/getMyMvList
- 获取我关注的主播正在直播中的数量：http://mo.fanxing.kugou.com/focus/liveCount
- 订阅与取消订阅同时进行：http://mo.fanxing.kugou.com/focus/doMixNotice
- 获取订阅列表：http://mo.fanxing.kugou.com/focus/noticeList
- 首页关注列表(新)，只返回在线主播：http://mo.fanxing.kugou.com/focus/followListForIndex
- 我关注的艺人列表：http://mo.fanxing.kugou.com/focus/starFollowList
- 是否订阅：http://mo.fanxing.kugou.com/focus/isNotice
- 他人关注的用户（新）包含pc和移动信息：http://mo.fanxing.kugou.com/cdn/focus/mobileUserFollowList
- 发表评论/回复动作：http://mo.fanxing.kugou.com/photo/setComment
- 添加用户相册图片：http://mo.fanxing.kugou.com/photo/addPhoto
- 默认图片云存储请求地址:http://image.upload.kugou.com/v2/stream_upload
- 默认图片云存储断点上传请求地址:http://image.upload.kugou.com/v2/stream_upload_chunk
- 删除相册评论：http://mo.fanxing.kugou.com/photo/delPhotoCommet
- 删除相册图片：http://mo.fanxing.kugou.com/photo/delPhoto
-  获取他人图片评论/回复列表：http://mo.fanxing.kugou.com/cdn/photo/getHeCommentList
- 获取图片评论/回复列表：http://mo.fanxing.kugou.com/photo/getCommentList
- 举报用户相册图片：http://mo.fanxing.kugou.com/photo/question
- 默认文件上传请求地址:http://mo.fanxing.com/upload
- 默认文件上传请求地址:http://mo.fanxing.kugou.com/upload
- 获取其他人的照片列表：http://mo.fanxing.kugou.com/cdn/user/getUserPhoneList
- PK房PK信息(PK进度)：http://mo.fanxing.kugou.com/cdn/pkroom/getPkDetail
- 本场贡献榜查询接口：http://mo.fanxing.kugou.com/cdn/pkroom/contributionList
- PK房PK信息(进房使用)：http://mo.fanxing.kugou.com/cdn/pkroom/getPkInfo
- 礼物列表查询接口：http://mo.fanxing.kugou.com/cdn/pkroom/pkGiftList
- 获取繁星推送配置接口：http://mo.fanxing.com/mfx/cdn/push/config
- 获取人气榜接口：http://mo.fanxing.com/mfx/cdn/chart/getPopList
- 获取财富榜接口：http://mo.fanxing.com/mfx/cdn/chart/getRichList
- 获取点播榜接口：http://mo.fanxing.com/mfx/cdn/chart/getSongList
- 获取明星榜：http://mo.fanxing.com/mfx/cdn/chart/getStarList
-  获取排行榜前3名榜单：http://mo.fanxing.com/mfx/cdn/chart/getChartList
- 获取充值活动列表：http://mo.fanxing.com/mfx/logic/recharge/activity_list_v2
- 获取用户首充状态：http://mo.fanxing.com/mfx/logic/recharge/userRecharegeState
-  推荐关注(根据所在城市地理位置推荐：http://mo.fanxing.com/mfx/focus/recommend
- 搜索关键字匹配接口：http://mo.fanxing.com/mfx/search/v1/hot_words.json
- 获取推荐主播列表：http://mo.fanxing.com/mfx/mps/cdn/mobileLive/getRecommendList
- 获取某一条分类N条搜索结果：http://mo.fanxing.com/mfx/search/v1/type_more.json
- 3.0版本新增的全局搜索接口：http://mo.fanxing.com/mfx/search/v1/type_all.json
- 上报搜索次数:：http://mo.fanxing.com/mfx/pt_search/stat/v1/room.json
- 本周推荐 - 搜索：：http://mo.fanxing.com/mfx/cdn/room/weekRecommend
- 签到天数对应的奖品信息：http://mo.fanxing.com/mfx/cdn/user/getsigninAwardlist
- 获取用户当月签到信息：http://mo.fanxing.com/mfx/user/getSigninRecord
- 签到：http://mo.fanxing.com/mfx/user/signin
- 上报歌词进度地址：http://songrpt.room.fanxing.com/song/
- 上报歌词进度地址：http://songrpt.fanxing.kugou.com/song/
- 观众请求点播歌曲, 支持点歌券：http://mo.fanxing.com/mfx/song/requestPlaySongByCard
- 主播预设歌单：http://mo.fanxing.com/mfx/cdn/song/preseted
- 主播的播放歌单：http://mo.fanxing.com/mfx/song/singingList
-  获取我的收款账号列表：http://mo.fanxing.com/mfx/mps/finance/getMyAccountList
- 星豆提现：http://mo.fanxing.com/mfx/mps/finance/beanSettlement
- 初次绑定收款方式：http://mo.fanxing.com/mfx/mps/finance/bundlingPayWay
- 重新设置提现密码(兑换密码：http://mo.fanxing.com/mfx/mps/finance/resetCashPassword
- 提现密码设置：http://mo.fanxing.com/mfx/mps/finance/setCashPassword
-  验证提现密码：http://mo.fanxing.com/mfx/mps/finance/checkPassword
- 修改提现密码：http://mo.fanxing.com/mfx/mps/finance/changePassword
- 兑换星币：http://mo.fanxing.com/mfx/mps/finance/exchangeCoin
- 获取我的收益信息：http://mo.fanxing.com/mfx/mps/finance/getMyBeanInfo
- 获取我的工资信息：http://mo.fanxing.com/mfx/mps/finance/getMyWagesInfo
- 发送兑换密码验证短信：http://mo.fanxing.com/mfx/mps/finance/smsVerificationPass
- 验证短信验证码：http://mo.fanxing.com/mfx/mps/finance/checkValidateCode
- 获取工资记录：http://mo.fanxing.com/mfx/mps/finance/wagesRecord
- 获取提现记录：http://mo.fanxing.com/mfx/mps/finance/exchangeCashRecord
- 获取星币兑换记录：：http://mo.fanxing.com/mfx/mps/finance/exchangeCoinRecord
- 修改收款方式：http://mo.fanxing.com/mfx/mps/finance/updatePayWay
-  检查是否设置提现密码密码：http://mo.fanxing.com/mfx/mps/finance/whetherCashPassword
- 是否已添加收款方式：http://mo.fanxing.com/mfx/mps/finance/whetherPayWay
- 获取主播星粉集合（主播的谁是我的星粉界面）：http://mo.fanxing.com/mfx/room/getStarfansByStar
-  获取我（普通用户和艺人）是哪些主播的星粉列表：http://mo.fanxing.com/mfx/room/getStarfansByUser
- 查询用户是否是主播：http://mo.fanxing.com/mfx/cdn/room/isStar
- 获取星月坊详细信息：http://mo.fanxing.com/mfx/cdn/interview/getDetail
- 获取Banner：http://mo.fanxing.com/mfx/cdn/interview/getBanner
- 获取星月坊节目列表：http://mo.fanxing.com/mfx/cdn/interview/history_list
- 配置：http://mo.fanxing.com/mfx/cdn/start/config
- 配置：http://mo.fanxing.com/mfx/cdn/ack/plist
- 获取初始化配置(直播间全屏开关、关注艺人推公告开关)：http://mo.fanxing.com/mfx/cdn/room/getInitConfig
-  获取上传的HOST及PORT：http://mo.fanxing.com/mfx/upload/addr
-  批量关注/取消关注接口：http://mo.fanxing.com/mfx/focus/doMixFollow
- 批量查询用户是否关注其他用户：http://mo.fanxing.com/mfx/focus/batchIsFollow
-  用户是否关注其他用户：http://mo.fanxing.com/mfx/focus/isFollow
- 繁星获取用户信息接口--获取别人的信息：http://mo.fanxing.com/mfx/cdn/user/getUserInfo
- 繁星获取用户信息接口--获取自己的信息：http://mo.fanxing.com/mfx/user/getUserInfo
- 繁星获取用户星币接口：http://mo.fanxing.com/mfx/user/getUserCoin
- 第二个繁星登录接口：http://mo.fanxing.com/mfx/user/login/v1
- 昵称校验接口：http://mo.fanxing.com/mfx/user/verifyNickname
- 客态获取粉丝列表：http://mo.fanxing.com/mfx/cdn/user/get_Fans_List
- 客态获取关注列表：http://mo.fanxing.com/mfx/cdn/user/get_follows_list
- 分页获取主播的数字专辑列表：http://mo.fanxing.com/mfx/cdn/user/getOtherAlbumList
- 获取在线主播数：http://mo.fanxing.com/mfx/cdn/index/onlineStars
-  普通直播间送礼（购买）数字专辑：http://mo.fanxing.com/mfx/gift/sendAlbumGift
-  修改个人资料：http://mo.fanxing.com/mfx/user/setUserInfo
- 用户举报：http://mo.fanxing.com/mfx/user/report
  

酷狗Live

- 访谈类直播间检查是否已订阅（需要登录）：http://live.kugou.com/kugoulive/interviewStudio/checkSubscribeTalkkShow
- 访谈类直播间 获取帐号绑定的手机号（需要登录）：http://live.kugou.com/kugoulive/interviewStudio/userPhoneNum
- 验证预约订阅：http://live.kugou.com/kugoulive/concert/checkSubscribe
- 星主播列表：http://live.kugou.com/kugoulive/concert/chatReview
- 星主播列表：http://live.kugou.com/kugoulive/concert/cdn/getConcertListByTypeAndStatusForApp
- 星主播列表：http://live.kugou.com/kugoulive/concert/getConcertBarrage
- 星主播列表：http://live.kugou.com/kugoulive/concert/statisPlayNum
- kugoulive预约：http://live.kugou.com/kugoulive/concert/subscribe
- 获取直播间活动：http://live.kugou.com/kugoulive/concert/getConcertListByIds
- 登陆用户进房：http://live.kugou.com/kugoulive/room/enterRoomInfo
- 游客进房：http://live.kugou.com/kugoulive/room/guestEnterRoomInfo
- 获取首页Banner信息：http://live.kugou.com/kugoulive/home/getBannerPics
-  获取荧光棒初始值：http://live.kugou.com/kugoulive/giftstar/enterRoomStarInit
-  获取首页节目单：http://live.kugou.com/kugoulive/home/listPlayBill
- 获取演唱会信息：http://live.kugou.com/kugoulive/room/cdn/getEnterRoomInfo
- 访谈类直播间嘉宾信息接口：http://live.kugou.com/kugoulive/interviewStudio/talkShowGuest
- 访谈类直播间送礼接口：http://live.kugou.com/kugoulive/interviewStudio/gift
- 访谈类直播间榜单接口：http://live.kugou.com/kugoulive/concert/cdn/getConcertListByTypeAndStatusForApp
- 访谈类直播间获取当前投票接口：http://live.kugou.com/kugoulive/interviewStudio/currentVote
- 访谈类直播间获取演唱会进房信息：http://live.kugou.com/kugoulive/interviewStudio/concert
-  访谈类直播间礼物列表接口：http://live.kugou.com/kugoulive/interviewStudio/gifts
- 礼物列表：http://live.kugou.com/kugoulive/gift/cdn/getGiftByIds
- 访谈类直播间座位信息接口：http://live.kugou.com/kugoulive/interviewStudio/grabSeat
- 访谈类直播间关注主播接口：http://live.kugou.com/kugoulive/interviewStudio/follow
- 访谈类直播间取消主播关注接口：http://live.kugou.com/kugoulive/interviewStudio/unFollow
- 礼物列表：http://live.kugou.com/kugoulive/gift/cdn/getPageGiftByConcertId
-  获取回顾MV列表：http://live.kugou.com/kugoulive/mv/cdn/getMvList
- 访谈类直播间座位信息接口：http://live.kugou.com/kugoulive/interviewStudio/seatInfo
- 送礼：http://live.kugou.com/kugoulive/gift/gifts
- 访谈类直播间榜单接口：http://live.kugou.com/kugoulive/interviewStudio/shineList
- 访谈类直播间订阅接口（已绑定手机号）：http://live.kugou.com/kugoulive/interviewStudio/subscribeTalkShow
- 访谈类直播间订阅：http://live.kugou.com/kugoulive/interviewStudio/subscribeTalkShowWitPhone
- 访谈类直播间取消订阅接口：http://live.kugou.com/kugoulive/interviewStudio/unsubscribeForMobile
- 访谈类直播间投票接口：http://live.kugou.com/kugoulive/interviewStudio/vote
- 刷新荧光棒数：http://live.kugou.com/kugoulive/giftstar/heartbeatGiftStar
- 获取首页列表数据：http://live.kugou.com/kugoulive/home/v2/indexLivedata
- 获取直播间活动：http://live.kugou.com/kugoulive/concert/getH5Hides
- 送荧光棒：http://live.kugou.com/kugoulive/giftstar/sendGiftStar
- 访谈类直播间 发送验证码 ：http://live.kugou.com/kugoulive/home/sendValidationCode
- 在线观众列表：http://live.kugou.com/kugoulive/room/cdn/onlines
- 闪耀值排行榜：http://live.kugou.com/kugoulive/shine/cdn/getShineRanking
- 查询vip权限：http://live.kugou.com/kugoulive/kgvip/checkIsKgVip



登录注册相关URL

- 判断登录名是否给注册：http://userinfo.user.kugou.com/check
-  酷狗登陆接口：http://login.user.kugou.com/v1/login_by_pwd
- 酷狗修改密码接口：http://update.user.kugou.com/v1/modify_pwd
- 手机号码注册：http://reg.user.kugou.com/v1/reg_by_mobile_code
- 发送短信验证码（终端调用）：http://verifycode.service.kugou.com/v1/send_mobile_code2
- 酷狗用户令牌验证服务：http://token.user.kugou.com/v1/verify
- 更新用户登录手机，即绑定手机号：http://update.user.kugou.com/v1/update_login_mobile
- 游客用户第一次绑定手机：http://update.user.kugou.com/v1/update_login_mobile_yk
- 获取手机的绑定状态：http://userinfo.user.kugou.com/get_bind
- 获取用户数据服务：http://userinfo.user.kugou.com/get_user_info



APM 统计相关

APM 统计相关URL

- http://rt-m.kugou.com/v2/post
- http://d.kugou.com/v2/gen



BI 统计相关

BI上报默认地址：

- http://log.web.fanxing.com/pte
- http://log.web.kugou.com/pte
- http://log.web.kugou.com/klv
