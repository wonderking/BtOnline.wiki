最近看到gaoji.me 经常玩什么php的脚本，搞什么在线下载直播。
找了几个库，做了个在线的脚本，填入bt的链接，直接播放。

Node.js 正在路上。。。

https://github.com/qfdk/BtOnline

cd server
npm install &&npm start
复制代码


默认是3000 端口

用php 结合nginx 跳转一下就好

<?php
    header("Location: http://xxx:3000");
    die();
复制代码

欢迎大家先来个小星星，收集点儿星星，才有动力写后端，磁力链接之类的东西。
看星星情况进行更新。

https://youtu视频地址be/xJa-degjfeU

测试地址 ： http://bt.qfdk.me （大佬们别玩儿坏了）



2017-01-10 : 拖拽做种，Socket.io 进行前后端交流。下一步计划没人生产一个随机id 
2017-01-09 : 尝试修改跨域问题。
2017-01-08 : 继续更新前端，基本上可以玩儿了。
2017-01-07 ：最新更新，前端后端分离。前端可以独立运行必须需要支持WebRTC的浏览器。后端Node.js 离线文件功能开发ing
感谢有些朋友私信的建议。