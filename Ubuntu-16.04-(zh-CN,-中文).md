> 基于 EFB v1.2 build 20170111。之后的版本可能会略有不同。

# 安装 Python 与非 Python 依赖
> 注：以下安装的部分软件包可能已经预安装在你的系统中。但请注意将已安装的 Python 3 版本升级到 3.5 或以上。  

```bash
sudo apt-get install python3.5 libopus0 ffmpeg libmagic1 python3-pip git nano
```

#下载源码并安装 Python 依赖

```bash
git clone https://github.com/blueset/ehForwarderBot.git && cd ehForwarderBot
pip3 install -r requirements.txt
{sudo apt-get install python3-setuptools
sudo easy_install3 pip}
```

# 创建 Telegram Bot
要创建一个新的 Bot，要先向 [@BotFather](https://telegram.me/botfather) 发起会话。发送指令 /newbot 以启动向导。期间，你需要指定这个 Bot 的名称与用户名（用户名必须以 bot 结尾）。完毕之后 [@BotFather](https://telegram.me/botfather) 会提供给你一个密钥（Token），妥善保存这个密钥。请注意，为保护您的隐私及信息安全，请不要向任何人提供你的 Bot 用户名及密钥，这可能导致聊天信息泄露等各种风险。  

1. 发送 /setprivacy 到 [@BotFather](https://telegram.me/botfather)，选择刚刚创建好的 Bot 用户名，然后选择 “Disable”.  
2. 发送 /setjoingroups 到 [@BotFather](https://telegram.me/botfather)，选择刚刚创建好的 Bot 用户名，然后选择 “Enable”.
3. 发送 /setcommands 到 [@BotFather](https://telegram.me/botfather)，选择刚刚创建好的 Bot 用户名，然后发送如下内容：
```
link - 将会话绑定到 Telegram 群组
chat - 生成会话头
recog - 回复语音消息以进行识别
extra - 获取更多功能
```
# 获取 Telegram ID
很多现存的 Bot 也提供了 ID 查询服务，直接向其发送特定的指令即可获得自己的数字 ID。在这里介绍一些接触过的。

+ [@get_id_bot](https://t.me/get_id_bot) 发送 /start
+ [@XYMbot](https://t.me/xymbot) 发送 /whois
+ [@mokubot](https://t.me/mokubot) 发送 /whoami
+ [@GroupButler_Bot](https://t.me/groupbutler_bot) 发送 /id
+ [@jackbot](https://t.me/jackbot) 发送 /me
+ [@userinfobot](https://t.me/userinfobot) 发送任意文字
+ [@orzdigbot](https://t.me/orzdigbot) 发送 /user


# 配置 EFB 和 Telegram 主端
首先创建存储用文件夹并赋予其权限。回到 VPS 上 ehForwarderBot 目录。（不出意外的话你应该还在这个目录）

```bash
mkdir -m 777 storage
```

然后复制并编辑配置文件。

```bash
cp config.sample.py config.py
editor config.py
```

在配置文件中，token 后引号里面的内容替换为你之前获得的 Bot 密钥，admins 后方括号里面填入你自己的 Telegram ID。后面的 6 行是用来配置语音转文字功能的，不是必要功能，目前可以删除各行。如果有兴趣启用该功能的，请到各平台申请 API keys。详情请参见[文档](https://ehforwarderbot.readthedocs.io/)的「ETM」章节。

#启动 EFB

```bash
python3 daemon.py start
```

扫描完成之后，手机上会显示「网页微信已登录」，这是因为 EFB 微信从端使用了网页版微信的接口。当终端显示：Start auto replying. 时，即代表登陆成功，这时候就可以按下 Ctrl + C 来隐藏输出了。

#重启 EFB


```
python3 daemon.py restart

```





