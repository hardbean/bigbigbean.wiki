<div style="margin: 32px 0px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: 400; color: rgb(74, 74, 74); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div style="margin: 0px -4px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: normal; color: rgb(74, 74, 74);"><a href="https://app.yinxiang.com/OutboundRedirect.action?dest=https%3A%2F%2Fcloud.tencent.com%2Fdeveloper" style="margin: 0px 4px; padding: 0px; border: 0px; line-height: 24px; overflow-wrap: break-word; color: rgb(0, 82, 217); text-decoration: none; display: inline-block; vertical-align: middle; font-size: 16px; position: relative;"><br class="Apple-interchange-newline">社区首页</a><span style="line-height: 24px; display: inline-block; font-size: 16px; color: rgb(0, 82, 217); margin: 0px 4px;">&gt;</span><a href="https://app.yinxiang.com/OutboundRedirect.action?dest=https%3A%2F%2Fcloud.tencent.com%2Fdeveloper%2Fcolumn" style="margin: 0px 4px; padding: 0px; border: 0px; line-height: 24px; overflow-wrap: break-word; color: rgb(0, 82, 217); text-decoration: none; display: inline-block; vertical-align: middle; font-size: 16px; position: relative;">专栏</a><span style="line-height: 24px; display: inline-block; font-size: 16px; color: rgb(0, 82, 217); margin: 0px 4px;">&gt;</span><a href="https://app.yinxiang.com/OutboundRedirect.action?dest=https%3A%2F%2Fcloud.tencent.com%2Fdeveloper%2Fcolumn%2F2319" style="margin: 0px 4px; padding: 0px; border: 0px; line-height: 24px; overflow-wrap: break-word; color: rgb(0, 82, 217); text-decoration: none; display: inline-block; vertical-align: middle; font-size: 16px; position: relative;">从零开始学自动化测试</a><span style="line-height: 24px; display: inline-block; font-size: 16px; color: rgb(0, 82, 217); margin: 0px 4px;">&gt;</span><span style="line-height: 24px; display: inline-block; vertical-align: middle; font-size: 16px; margin: 0px 4px; position: relative; color: rgb(151, 163, 183);">正文</span></div></div><div style="margin: 0px 0px 20px; padding: 0px; border-width: 0px 0px 1px; border-top-style: initial; border-right-style: initial; border-bottom-style: solid; border-left-style: initial; border-top-color: initial; border-right-color: initial; border-bottom-color: rgb(214, 219, 227); border-left-color: initial; border-image: initial; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: 400; color: rgb(74, 74, 74); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div style="margin: 0px 0px 20px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: normal; color: rgb(74, 74, 74);"><div style="margin: 0px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: normal; color: rgb(74, 74, 74);"><h2 style="margin: 0px; padding: 0px; border: 0px; font-family: Helvetica, Arial, &quot;Droid Sans&quot;, sans-serif; font-weight: 500; font-size: 24px; line-height: 32px; display: inline; color: rgb(0, 0, 0); vertical-align: middle;">Flask 学习-86.Flask-APScheduler 创建定时任务</h2></div></div><div style="margin: 0px 0px 12px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: normal; color: rgb(74, 74, 74); display: flex; align-items: center; justify-content: space-between;"><div style="margin: 0px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: normal; color: rgb(74, 74, 74); display: flex; align-items: center;"><div style="margin: 0px 24px 0px 0px; padding: 0px; border: 0px; line-height: 1.75; font-family: gotham; font-size: 16px; font-weight: normal; color: rgb(74, 74, 74); vertical-align: middle;"><span style="line-height: 20px; font-size: 12px; color: rgb(151, 163, 183);">发布于 2023-01-03 12:59:29</span></div>
前言
Flask-APScheduler是根据APScheduler编写的一个flask模块，它提供了API管理任务。

Advanced Python Scheduler（APScheduler）是一个Python库，可让Python代码稍后执行，一次或定期执行。

环境准备
pip安装

pip install Flask-APScheduler
官网地址https://viniciuschiele.github.io/flask-apscheduler/index.html
文档参考https://leezhonglin.github.io/2019/05/09/Flask-APScheduler

Flask-APScheduler是基于APScheduler库开发的Flask拓展库。APScheduler的全称是Advanced Python Scheduler。
允许您将Python代码安排为稍后执行，可以只执行一次，也可以定期执行。您可以随时添加新作业或删除旧作业。
如果您将作业存储在[数据库](https://app.yinxiang.com/OutboundRedirect.action?dest=https%3A%2F%2Fcloud.tencent.com%2Fsolution%2Fdatabase%3Ffrom%3D20065%26from_column%3D20065)中，那么调度程序重启后它们也将存活下来并保持其状态。
当调度器重新启动时，它将运行它在离线时应该运行的所有作业，APScheduler文档https://link.zhihu.com/?target=https%3A//apscheduler.readthedocs.io/en/latest/index.html。

基本概念

apscheduler 四个组件:

triggers：
任务触发器组件，提供任务触发方式
job stores：
任务商店组件，提供任务保存方式
executors：
任务调度组件，提供任务调度方式
schedulers：
任务调度组件，提供任务工作方式
triggers 3种触发方式

date：
固定日期触发器，任务只运行一次
interval 时间间隔触发器
cron 定时任务触发
job stores 支持四种任务存储方式

memory：
默认配置任务存在内存中
mongdb：
支持文档[数据库存储](https://app.yinxiang.com/OutboundRedirect.action?dest=https%3A%2F%2Fcloud.tencent.com%2Fproduct%2Fcrs%3Ffrom%3D20065%26from_column%3D20065)
sqlalchemy：
支持关系数据库存储
redis：
支持键值对数据库存储
schedulers
调度器主要分三种，一种独立运行的，一种是后台运行的，最后一种是配合其它程序使用

BlockingScheduler: 当这个调度器是你应用中 唯一要运行 的东西时使用
BackgroundScheduler: 当 不运行其它框架 的时候使用，并使你的任务在 后台运行
AsyncIOScheduler: 当你的程序是 异步IO模型 的时候使用
GeventScheduler: 和 gevent 框架配套使用
TornadoScheduler: 和 tornado 框架配套使用
TwistedScheduler: 和 Twisted 框架配套使用
QtScheduler: 开发 qt 应用的时候使用
Flask-APScheduler 中默认使用的就是 BackgroundScheduler

triggers 触发器

triggers支持三种任务触发方式

date：固定日期触发器，任务只运行一次，运行完毕自动清除；若错过指定运行时间，任务不会被创建

使用示例

scheduler.add_job(start_system, 'date', run_date='2019-4-24 00:00:01', args=['text'])
interval 时间间隔触发器，每个一定时间间隔执行一次。
| 参数 | 说明 |
| —— |—- |
| weeks (int) | 间隔几周 |
| days (int) | 间隔几天 |
| hours (int) | 间隔几小时 |
| minutes (int) | 间隔几分钟 |
| seconds (int) | 间隔多少秒 |
| start_date (datetime 或 str) | 开始日期 |
| end_date (datetime 或 str) | 结束日期 |

使用示例

scheduler .add_job(alarm_job, 'interval', hours=2, start_date='2019-4-24 00:00:00' , end_date='2019-4-24 08:00:00')
cron 定时任务触发

参数

说明

year (int 或 str)

表示四位数的年份 （2019）

month（int    str）

月 (范围1-12) 可以是int类型，也可以是str类型

day（int    str）

日 (范围1-31）

week（int    str）

周 (范围1-53)

day_of_week (int    str)

表示一周中的第几天，既可以用0-6表示也可以用其英语缩写表示

hour (int    str)

表示取值范围为0-23时

minute (int    str)

表示取值范围为0-59分

second (int    str)

表示取值范围为0-59秒

start_date (datetime    str)

表示开始时间 可以是datetime类型，也可以是str类型

end_date (datetime    str)

表示结束时间

timezone (datetime.tzinfo    str)

表示时区取值

表示每 10 秒执行该程序一次，相当于interval 间隔调度中seconds = 10

sched.add_job(my_job, 'cron', second = '*/10')
快速开始
一个简单的示例

from flask import Flask
from flask_apscheduler import APScheduler
import time

class Config(object):
    SCHEDULER_TIMEZONE = 'Asia/Shanghai'  # 配置时区
    SCHEDULER_API_ENABLED = True  # 添加API

scheduler = APScheduler()

# interval example, 间隔执行, 每10秒执行一次
@scheduler.task('interval', id='task_1', seconds=10, misfire_grace_time=900)
def task1():
    print('task 1 executed --------', time.time())

# cron examples, 每5秒执行一次 相当于interval 间隔调度中seconds = 5
@scheduler.task('cron', id='task_2', second='*/20')
def task2():
    print('task 2 executed --------', time.time())

if __name__ == '__main__':
    app = Flask(__name__)
    app.config.from_object(Config())
    scheduler.init_app(app)
    scheduler.start()
    app.run()
执行结果

task 1 executed -------- 1665392432.7244706
task 1 executed -------- 1665392433.6400995
task 2 executed -------- 1665392440.0005376
task 2 executed -------- 1665392440.0157993
执行结果会发现有bug，任务会执行2次，

可以在app.run()加上参数use_reloader=False

    app.run(use_reloader=False)
如果上面方法不能解决，在网上看到可以用单例模式解决https://blog.csdn.net/liyacai_20120512/article/details/121190800

使用add_job() 添加任务
除了上面的装饰器方法，还可以用add_job() 添加任务

from flask import Flask
from flask_apscheduler import APScheduler
import time

class Config(object):
    SCHEDULER_TIMEZONE = 'Asia/Shanghai'  # 配置时区
    SCHEDULER_API_ENABLED = True  # 添加API

scheduler = APScheduler()

def task1(x):
    print(f'task 1 executed --------: {x}', time.time())

def task2(x):
    print(f'task 2 executed --------: {x}', time.time())

if __name__ == '__main__':
    app = Flask(__name__)
    app.config.from_object(Config())
    scheduler.init_app(app)
    # add_job() 添加任务
    scheduler.add_job(func=task1, args=('循环',), trigger='interval', seconds=5, id='interval_task')
    scheduler.add_job(func=task2, args=('定时任务',), trigger='cron', second='*/10', id='cron_task')
    scheduler.start()
    app.run(use_reloader=False)
运行结果

task 1 executed --------: 循环 1665393635.2983236
task 2 executed --------: 定时任务 1665393640.0021677
task 1 executed --------: 循环 1665393640.2968209
task 1 executed --------: 循环 1665393645.2960336
使用上下文操作数据库
如果正在使用 Flask-SQLAlchemy 并在定时任务中执行数据库操作，需要提供 Flask 应用程序上下文:

from flask_apscheduler import APScheduler
scheduler = APScheduler()

@scheduler.task(
     "interval",
      id="update_news_graph_job",
     minutes = 16
 )
def update_news_graph():

        # 提供flask上下文对象
        with scheduler.app.app_context():
            result = db.session.execute(query_sql)
前提是 scheduler 需要在flask中注册:

    scheduler.init_app(app)
    scheduler.start()
日志设置
如果定时任务执行间隔几秒钟, 调度程序的日志会很多,可以设置调度程序日志级别或完全禁用:

#设置调度程序的日志级别, 原本级别为info

scheduler.start()
scheduler.add_job(every_minute, trigger='cron', second=0, id='every_minute')
logging.getLogger('apscheduler.executors.default').setLevel(logging.WARNING)


#或者禁用调度程序日志
logging.getLogger('apscheduler.executors.default').propagate = False
文章分享自微信公众号：

从零开始学自动化测试
扫码关注公众号

本文参与 腾讯云自媒体分享计划，欢迎热爱写作的你一起参与！
原始发表：2022-10-11，如有侵权请联系 cloudcommunity@tencent.com 删除

linux
https
python
网络安全
登录后参与评论
相关文章
笔记︱利用python + flask制作一个简易本地restful API
原版官网：http://flask-restful.readthedocs.io/en/latest/ 中文官网：http://www.pythondoc.com/Flask-RESTful/quickstart.html python3下载： pip install flask-restful . 一、案例解析 由一个完整案例解析： from flask import Flask from flask.ext.restful import reqparse, abort, Api, Resourc
2018-01-02
1.3K
​在 OS X 系统上快速上手 Docker 技术 （对 Docker 还不够熟悉？ 从这里开始吧！）
2018-01-02
693
年底总结一下Python WEB最好用的几个框架，让你有一个系统的了解
2018-01-12
2K
Nodejs学习笔记（十二）--- 定时任务（node-schedule)
node.js
写在之前 　　在实际开发项目中，会遇到很多定时任务的工作。比如：定时导出某些数据、定时发送消息或邮件给用户、定时备份什么类型的文件等等 　　一般可以写个定时器，来完成相应的需求，在node.js中自已实现也非常容易，接下来要介绍的是node-schedule来完成定时任务 　　下面就用示例来说明一下node-schedule的用法。 　　node-schedule：https://github.com/node-schedule/node-schedule 　　安装： npm install node-sc
Porschev
2018-01-16
1.4K0
flask-script
flask
python
关于flask_script flask_script扩展提供向Flask插入外部脚本的功能，包括运行一个开发用的服务器，一个定制的Python shell，设置数据库的脚本，cronjobs，及其他运行在web应用之外的命令行任务；使得脚本和系统分开； Flask Script和Flask本身的工作方式类似，只需定义和添加从命令行中被Manager实例调用的命令； 官方文档：http://flask-script.readthedocs.io/en/latest/ 要使用flask-script需要先安装
用户1214487
2018-01-24
5880
Github Python网页框架资源集合，包括Django、Flask、Tornado等
python
github
Django Django - Django。 Channels - Channels旨在增强Django的异步能力，同时让Django不仅仅局限于Request-Response模型，能够支持WebSocket、HTTP2推送和背景任务。2015年出现的十大流行Python库 。 Django-Baker - Django Baker可以帮助开发者快速启动项目。只要提供app名称，Django Baker就可以根据models.py文件中的models，自动生成视图、表单、URL、admin页面以及
Python中文社区
2018-01-31
1.8K0
Flask一步步搭建web应用
其他
專 欄 ❈ 夏轩，Python中文社区专栏作者。 博客：http://blog.csdn.net/u012734441 ❈ 1.flask介绍 2.所需工具和环境 3.搭建flaskApp 4.具体程序编写 5.综上 1.flask介绍 flask是一款十分轻量级的python Web应用框架，也被认为是一种微框架，我最初喜欢使用是因为flask中提供的那一套使用的注解跟我当时在公司中使用java开发的系统，里面使用的restful的框架jersey的用法比较像，都十分方便，简洁，等到我熟悉使用flas
Python中文社区
2018-01-31
6800
Java并发学习之定时任务的几种玩法
java
Java中创建和玩转定时任务 定时任务，在日常工作中，可以说是一个算是一个常见的需求场景，比如定时数据校验，数据报表输出，报警等 0. 前言 前面一篇博文《Java并发学习之四种线程创建方式的实现与对比》, 有朋友指出线程池的方式应该算不上新的方式，而应该把Timer方式创建线程加上 这个却是我个人见识不够，写的时候没有想到Timer这种场景了，所以说分享学习记录，不仅仅可以帮助别人，自己也会因此收益 感谢@超大小龙虾 的指正，同时欢迎各位大侠对小弟多多指教 I. 定时任务创建的几种方式 这里给出几种个人
一灰灰blog
2018-02-06
1.3K0
如何将机器学习的模型部署到NET环境中？
机器学习
.net
python
r 语言
【IT168 资讯】对于以数据为中心的工程师来说，Python和R是数据中心最流行的编程语言之一。但是，它们并不总是构建应用程序的其余部分的语言。这就是为什么你有时需要找到一种方法，将用Python或R编写的机器学习模型部署到基于.NET等语言的环境中。 在本文中，将为大家展示如何使用Web API将机器学习模型集成到.NET编写的应用程序中。 输入：Flask 我们可以使用Flask作为共享和主持机器学习预测的一种方式。让我们使用来自著名的Kaggle比赛的Titanic 数据集。首先，创建一个新文件，并
企鹅号小编
2018-02-08
7230
使用深度学习训练聊天机器人与人对话
深度学习
聊天机器人是“通过听觉或文本方法进行对话的计算机程序”，苹果的Siri, 微软的Cortana, 谷歌助手和亚马逊的Alexa是当下最流行的四种会话代理，它们能帮助你获得出行路线，检查运动项目的得分，给你通讯录里的人打电话并且可能会意外地让你订购一个$170的玩偶屋。 这些产品都有听觉接口，会话代理通过语音信息与你对话。在这篇文章中，我们将更多地关注只采用文本操作的聊天机器人。Facebook一直在大力投资FB Messenger机器人，它允许小型企业和组织创建机器人来提供用户支持和提出问题。聊天机器人已经
AiTechYun
2018-03-02
1.6K0
mysql创建定时执行存储过程任务
云数据库 SQL Server
存储
sql
sql语法很多，是一门完整语言。这里仅仅实现一个功能，不做深入研究。 目标：定时更新表或者清空表。 案例：曾经做过定时清空位置信息表的任务。（然而，当时并未考虑服务器挂掉后的情况） 本次测试：每5s更新表字段+1 1.prepare 创建一个表： DROP TABLE IF EXISTS `test_sche`; CREATE TABLE `test_sche` ( `id` int(11) NOT NULL, `counts` int(11) DEFAULT NULL, PRIMARY KEY
Ryan-Miao
2018-03-13
2.1K0
Python爬虫代理IP池
python
分布式
目录[-] 在公司做分布式深网爬虫，搭建了一套稳定的代理池服务，为上千个爬虫提供有效的代理，保证各个爬虫拿到的都是对应网站有效的代理IP，从而保证爬虫快速稳定的运行，当然在公司做的东西不能开源出来。不过呢，闲暇时间手痒，所以就想利用一些免费的资源搞一个简单的代理池服务。 1、问题 代理IP从何而来？ 刚自学爬虫的时候没有代理IP就去西刺、快代理之类有免费代理的网站去爬，还是有个别代理能用。当然，如果你有更好的代理接口也可以自己接入。 　　免费代理的采集也很简单，无非就是：访问页面页面 —> 正则/
jhao104
2018-03-20
2.1K0
用Flask写后端接口
深度学习
此篇为全栈技能系列的第13篇。 往期： 技能之用iMovie制作预告片 手机App介绍视频：用QuickTime Player录制，keynote剪辑 利用Github免费制作app介绍主页 技能之H5 技能之AR技术入门 5个用法，关于Gif。 Nodejs全栈之开启https协议 Nodejs全栈之nginx配置文件 技能：Electron开发桌面级应用 手机App介绍视频：用QuickTime Player录制，keynote剪辑 利用Github免费制作app介绍主页 用expo，从0到1 轻松学r
mixlab
2018-04-17
3.1K0
2017年最全的数据科学学习计划（完结篇）
github
开源
git
注： 在PPV课微信公众号回复“数据科学计划”获取PDF全文，内附学习资料网址推荐，让学习直达源头，不用找度娘更省心！ 本文为2017年最全的数据科学学习计划（1）续篇，欢迎小伙们收藏转发学习。 3.5构建个人资料 建议时间：8周（2017年9月-2017年10月） 主题内容： 3.5.1使用GitHub 3.5.2竞赛练习 3.5.3论坛 3.5.1使用GitHub 对于数据科学家来说，有一个GitHub配置文件来管理他/她所做过的项目的所有代码是非常重要的。这样将来你的雇主就可以看到你做了哪些项目，
小莹莹
2018-04-19
1.1K0
Python 资源大全中文版
python
github
GitHub 上有一个 Awesome - XXX 系列的资源整理,资源非常丰富，涉及面非常广。awesome-python 是 vinta 发起维护的 Python 资源列表，内容包括：Web框架、网络爬虫、网络内容提取、模板引擎、数据库、数据可视化、图片处理、文本处理、自然语言处理、机器学习、日志、代码分析等。 版权是　https://github.com/jobbole/awesome-python-cn ---- 具体内容 环境管理 管理 Python 版本和环境的工具 p：非常简单的交互式 p
若与
2018-04-25
2.7K0
Flask 学习篇一： 搭建Python虚拟环境，安装flask,并设计RESTful API。
python
前些日子，老师给我看了这本书，于是便开始了Flask的学习 ? GitHub上的大神，于是我也在GitHub上建了一个Flask的项目。 有兴趣可以看看： https://github.com/SilentCC/FlaskProject 首先了解Flask是一个Web应用框架，它是用Python写的。 在Flask框架下，我们设计一个RESTful API. 其次了解RESTful ，RESTful 是一种Web架构风格，可以降低开发的复杂性，提高系统的可伸缩性。目前大概有三种主流的Web服务实现方案，
ShenduCC
2018-04-27
1.5K0
Python Web 框架大乱斗：哪个框架适合你？
其他
今天，有非常多的Python框架，用来帮助你更轻松的创建web应用。这些框架把相应的模块组织起来，使得构建应用的时候可以更快捷，也不用去关注一些细节（例如socket和协议），所以需要的都在框架里了。接下来我们会介绍不同的选项。 Python发源于八十年代后期。开发者是Centrum Wiskunde & Informatica的Guido van Rossum，这是位于荷兰阿姆斯特丹科学园区的一个数学和计算机科学研究中心。之后Van Rossum一直是Python开发很有影响的人物。事实上，社区成员给了
小小科
2018-05-03
6630
2017年Python 开发者应该关注的 7 个类库
其他
在 2016 年几个还不太知名的库引起了 Python 开发者的关注。在这篇博文中，我向大家揭示 这7 个 Python 类库，其中不包括像 Django，Flask 等已广为熟知的库，这些类库在 2017 年受到了众多开发者的关注，值得 Python 开发者参考和关注。 #1 Arrow 移动应用程序无处不在，而且全球人类都参与其中 – 无论是游戏，社交媒体，健康监控或其他。然而， Python 的标准数据/时间库的问题让它很难满足现代应用的需求，这些应用的目标受众生活在不同的地区和国家。Arrow
小小科
2018-05-03
7630
教程 | 如何使用Keras、Redis、Flask和Apache把深度学习模型部署到生产环境？
keras
云数据库 Redis
apache
深度学习
选自pyimagesearch 作者：Adrian Rosebrock 机器之心编译 参与：Jane W、黄小天 本文介绍了如何使用 Keras、Redis、Flask 和 Apache 将自己的深度学习模型迁移到生产环境。文中的大多数工具可以互换，比如 Keras 可替换成 TensorFlow 或 PyTorch，Django 可代替 Flask，Nginx 可代替 Apache。作者唯一不推荐替换的工具是 Redis。同时本文还对深度学习 REST API 进行了压力测试，这种方法可以轻松扩展到添加的
机器之心
2018-05-11
3K2
爬虫架构|Celery+RabbitMQ快速入门（四）整合版本
爬虫
python
前面用三篇文章断断续续写了Celery+RabbitMQ相关的文章。 爬虫架构|Celery+RabbitMQ快速入门（一）用工作任务分配的案例介绍了它们是如何配合工作的，如下图4-1所示： ? 图4-1 爬虫架构|Celery+RabbitMQ快速入门（二）讲了它们在项目中的简单使用流程，如下图4-2所示： ? 图4-2 RabbitMQ所在服务器，启动crontab设置 crontable -user user -e设置定时执行celery application应用； 在task.py文件
黄小怪
2018-05-21
1.6K0
点击加载更多