# 直播源复检报告（2026-12-31）

- 检测对象：live-cn.m3u（2026-12-26 版，214 条）
- 检测方式：Chrome UA 依次拉取 清单 → 子清单 → 首个分片(HTTP 200/206 且返回数据)；首轮 9 秒超时，失败项以 30 秒超时复测，人工复核边界项
- 结果：**可播 202 条 / 失效 12 条**，可用率 94.4%
- 同步产物：live-cn.m3u（202 条，已剔除失效项）、live-lite.m3u（83 条，仅主频道）

## 一、失效清单（12 条，已从 m3u 移除）

| 频道 | 分组 | 原因 | 地址 |
|---|---|---|---|
| CCTV风云足球 | 央视频道 | 302→tvzb404 重定向死循环（源已下线） | http://173.208.212.130:8181/720p/fyzq.m3u8 |
| CCTV风云音乐 | 央视频道 | 302→tvzb404 重定向死循环（源已下线） | http://173.208.212.130:8181/720p/fyyy.m3u8 |
| CCTV16 | 央视频道 | 302→tvzb404 重定向死循环（源已下线） | http://173.208.212.130:8181/720p/cctv16.m3u8 |
| CCTV央视台球 | 央视频道 | 302→tvzb404 重定向死循环（源已下线） | http://173.208.212.130:8181/720p/ystq.m3u8 |
| 湘潭综合 | 地方台 | 限速约30KB/s，800K码率跟不上，持续卡顿 | http://live.hnxttv.com:9601/live/xwzh/800K/tzwj_video.m3u8 |
| 巴中综合频道 | 地方台 | HTTP 404 | http://ocj2.kksmg.com/ocj1/ocj1.m3u8 |
| 亳州新闻频道 | 地方台 | 变体仅IPv6，当前网络无IPv6 | http://zbbf2.ahbztv.com/live/416.m3u8 |
| 亳州农村频道 | 地方台 | 变体仅IPv6，当前网络无IPv6 | http://zbbf2.ahbztv.com/live/418.m3u8 |
| Fujian Straits TV | Undefined | 502/连接超时（服务端不可用） | http://ip1.xiaomidadi.cn:8004/pull/Jz1noGIw0vdIts18/hls.m3u8 |
| Fujian Children's Channel | Kids | 502/连接超时（服务端不可用） | http://ip1.xiaomidadi.cn:8004/pull/gxKimx73f16rgA4w/hls.m3u8 |
| Xiamen Star TV China | Undefined | 502/连接超时（服务端不可用） | http://ip1.xiaomidadi.cn:8004/pull/7PXtTuHrH6KsOblC/hls.m3u8 |
| 三沙卫视 | 卫视频道 | HTTP 404 | http://livessws.hnntv.cn/live/ssws_260111hnntv.m3u8 |

## 二、可播清单（202 条）

| 分组 | 数量 | 频道 |
|---|---|---|
| 4K8K频道 | 2 | 苏州4K、河北4K |
| 央视IPV4 | 4 | CGTN纪录、CGTN英语、CGTN阿语、CGTN西语 |
| 央视频道 | 15 | CCTV1、CCTV10、CCTV11、CCTV12、CCTV13、CCTV15、CCTV17、CCTV2、CCTV3、CCTV4、CCTV5+、CCTV6、CCTV7、CCTV8、CCTV9 |
| 体育频道 | 1 | CCTV5 |
| 卡通频道 | 1 | CCTV14 |
| 卫视频道 | 32 | 安徽卫视、北京卫视、兵团卫视、重庆卫视、东方卫视、东南卫视、甘肃卫视、广东卫视、广西卫视、贵州卫视、海南卫视、河北卫视、河南卫视、黑龙江卫视、湖北卫视、湖南卫视、吉林卫视、江苏卫视、江西卫视、辽宁卫视、内蒙古卫视、宁夏卫视、青海卫视、山东卫视、山西卫视、陕西卫视、四川卫视、天津卫视、西藏卫视、延边卫视、云南卫视、浙江卫视 |
| General | 10 | Chaozhou Public Channel、Hunan Economy Channel、Guizhou TV (2160p)、Kangba TV、QTV-5、Siping TV、Yichang Sanxia General Channel、Yanbian Cinese Comprehensive Channel [Not 24/7]、Hebei TV (540p)、Dragon TV International |
| News | 5 | Chifeng Comprehensive News Chanel、Harbin Comprehensive News Channel、Chuxiong News Channel [Not 24/7]、Jingmen Comprehensive News Channel、Lanzhou Comprehensive News Channel |
| Movies | 2 | CHC Action (1080p)、Harbin Movie Channel |
| Lifestyle | 1 | QTV-2 |
| Culture | 1 | Lanzhou Culture & Tourism Channel |
| Travel | 1 | Yichang Sanxia Travel & Life Channel |
| Religious | 1 | Angel TV Chinese (720p) |
| Undefined | 7 | Hunan TV (2160p)、Xizang TV Tibetan、Xinjiang TV 8、Zhejiang International Channel、Xizang TV Chinese、Nei Monggol TV (960p)、VoA TV China (1080p) |
| (无分组·地方台) | 119 | 中央5台、中央7台、中央14台、深圳卫视、东辽综合、桦甸综合、辉南新闻综合、东丰综合、白山公共频道、长白山电视台、永吉综合频道、通化县综合、龙井综合、九台综合、梅河口综合、江源综合频道、广安公共频道、黑水新闻综合、夹江新闻综合、广安新闻综合、乐至综合频道、金川新闻综合、金川乡村频道、沐川综合频道、松潘新闻综合、营山电视台、苍南新闻综合、洞头综合频道、杭州余杭综合、杭州余杭平安、杭州萧山综合、金华东阳综合、金华兰溪综合、杭州余杭未来、丽水缙云综合、金华武义综合、丽水龙泉综合、丽水庆元综合、丽水青田综合、丽水遂昌综合、龙游新闻综合、丽水云和综合、丽水松阳综合、宁波余姚姚江、龙游生活娱乐、宁波象山综合、宁波余姚生活、平湖民生休闲、宁波余姚综合、平湖新闻综合、普陀新闻综合、衢州衢江综合、衢州开化综合、衢州开化国家公园、衢州龙游生活、衢州龙游综合、上虞新商都、绍兴上虞影视、绍兴上虞综合、温州永嘉综合、绍兴嵊州综合、文成二套、文成综合、萧山生活频道、诸暨新闻综合、萧山新闻综合、舟山嵊泗综合、荆门教育频道、荆门新闻、灵璧综合频道、娄底公共[0*0]、潜山新闻综合、句容影视频道、句容新闻综合、靖江新闻综合[853*480]、茌平综合频道[720*404]、句容生活频道、句容党建频道、武进新闻频道、武进生活频道、烟台公共频道、曹县新闻、烟台新闻综合、烟台影视频道、烟台经济科技、菏泽曹县新闻综合、晋城新闻、晋城公共、茌平生活频道[1280*720]、宁武综合、怀仁综合频道、壶关电视台、万载综合频道、荣昌综合频道、昌黎综合频道、衡山、清河经济综艺、任丘综合、清苑新闻频道、涉县新闻综合、璧山综合频道、双滦新闻频道、鹤岗新闻综合、枣强综合、上jie电视台、兴隆综合频道、新野综合、延津综合频道、永城新闻、焦作综合频道、焦作公共频道、石河子新闻综合、九师电视台、吉木萨尔综合、安阳新闻综合、安阳科教频道、云霄综合、可克达拉综合、奎屯汉语综合 |

## 三、复核说明

- 101.66.*.*:9901 电信酒店源首包需 15~20 秒，9 秒首轮超时属误判，30 秒复测 39 条全部通过（含 CCTV1–15 与省级卫视）。
- 衡山、鹤岗新闻综合：清单与分片均可完整下载（1.7MB/片），首轮报错系测试用 Range 请求与服务端 Content-Length 不一致所致，判定可用。
- 湘潭综合：可拉流但实测速率约 30KB/s，800K 码率无法持续播放，判定不可用。
- 亳州新闻/农村：主清单返回的变体地址为 IPv6 字面量，当前网络无 IPv6 出口，判定不可用。
- CCTV风云足球/风云音乐/CCTV16/央视台球：173.208.212.130:8181 经 302 跳转后落入 tvzb404 占位页并循环重定向，源已失效。
- Nei Monggol TV (960p) 的 EXTINF 内含未转义 http-user-agent 引号，已移除该属性（实测普通 Chrome UA 即可播放）。
