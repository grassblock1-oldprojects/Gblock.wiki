# 草方块 Wiki
<i><p id="hitokoto">:D 获取中...</p>
<script src="https://cdn.jsdelivr.net/npm/bluebird@3/js/browser/bluebird.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/whatwg-fetch@2.0.3/fetch.min.js"></script>
<script>
  fetch('https://v1.hitokoto.cn')
    .then(function (res){
      return res.json();
    })
    .then(function (data) {
      var hitokoto = document.getElementById('hitokoto');
      hitokoto.innerText = data.hitokoto; 
    })
    .catch(function (err) {
      console.error(err);
    })
</script></i>

## 总序
Hello there.I'm Grassblock.

这里是我的百科，在这里包含了窝的介绍以及一些常见问题。

_本文档也能够在gitbook上找到，[戳这儿](https://iamgrassbolck.gitbook.io/mydoc/)_

**此wiki仍在不断更新中**

你可以通过这些方式找到我：
[Email](mailto:grass_block@obagg.com)
[Telegram](https://t.me/gblock_cn)

**目录**

[TOC]

## SSR相关
**本页主题主要针对Android版本**
SSR，Shadowsocks r的全称 是一个科学上网的软件
### 下载
可以在
### 开始使用
（对于新手）不要想着内置的一个节点和订阅可用嗷

首先，找到提供节点的网站，频道等等
[这里是一个例子](https://lncn.org)
可以通过 Google 搜索到

之后 导入节点 （一般以ssr:// 开头）
打开 > 点击头部标题栏 > + 号 > 从剪切板导入
如果是 ssr 订阅 （一般看起来像个网站）
添加订阅 把原有的删掉（左滑） 点击确认并更新

### 安全性
_如果您非常注重安全，请阅读这里_

#### 对于使用共享节点
如果节点提供方定时（比如1h）删除一次网络日志（当然，大多数的都会这样做），那么相对比较安全，只要自己注意些（比如使用无痕窗口）就好

#### 对于自建节点
_主要是为了防止自己买的vps boom_
找到`功能设置 > 路由`，选择绕过局域网和中国大陆地址 ok！这样做可以尽可能防止某些墙内网站知晓你在科学上网。

如果您不共享，那么可能会减少boom的可能性 （x


**不要浏览一些奇奇怪怪的网站**

### 如何搭建
1. 找到合适的提供商 （eg: Azure）
2. 挑选服务器，进入后台
3. 运行SSR脚本 OK！
（相关教程可以通过 Google 搜索找到）

### 当无法连接墙外时
首先要测速 若无ping值则需要：

- 检查并更新订阅

- 检查节点端口

- 检查 SSR 中的路由配置

- 若以上设置都做了仍无作用，则需要检查你的网络

------- 本节完-------

## Telegram相关
_在这里可能话有些多，请谅解_

### 下载

可以在


