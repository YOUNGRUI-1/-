<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>锦华苑小区监控系统</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box}
        body{background:#f5f5f5;color:#333;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Microsoft YaHei","Helvetica Neue",sans-serif;font-size:15px;line-height:1.8;max-width:600px;margin:0 auto;min-height:100vh;transition:all .6s ease}
        body.game-mode{max-width:100%;background:#0a0a0a}
        #wechatShell{background:#fff;min-height:100vh}
        body.game-mode #wechatShell{display:none}
        .mp-header{background:#fff;padding:20px 16px 12px;text-align:center;border-bottom:1px solid #e5e5e5}
        .mp-name{font-size:17px;font-weight:700;color:#000;letter-spacing:1px}
        .mp-meta{font-size:12px;color:#999;margin-top:4px}
        .article-card{background:#fff;padding:0 16px 30px}
        .article-title{font-size:22px;font-weight:700;padding:20px 0 8px;line-height:1.4;color:#000}
        .article-meta{font-size:12px;color:#999;padding-bottom:15px;border-bottom:1px solid #e5e5e5;margin-bottom:15px}
        .article-meta span{margin-right:12px}
        .article-content{font-size:15px;color:#333;line-height:2}
        .article-content p{margin:12px 0}
        .article-content .highlight{background:#fff3cd;padding:2px 6px;border-radius:3px;font-weight:500}
        .article-content .quote-box{border-left:4px solid #576b95;padding:8px 12px;margin:15px 0;background:#f8f9fa;color:#555;font-size:14px}
        .article-content .red-text{color:#c44;font-weight:500}
        .article-content .obscured-wx{background:#333;color:#333;padding:0 4px;border-radius:2px;letter-spacing:2px;cursor:pointer;transition:all .4s;user-select:none}
        .article-content .obscured-wx:hover{background:#c44;color:#fff}
        .article-content .obscured-wx.revealed{background:transparent;color:#c44;letter-spacing:0;cursor:default}
        .broken-img{width:100%;height:180px;background:#1a1a1a;border:1px solid #333;border-radius:2px;margin:15px 0;display:flex;flex-direction:column;align-items:center;justify-content:center;position:relative;overflow:hidden}
        .broken-img .glitch-line{position:absolute;left:0;width:100%;height:2px;background:rgba(255,255,255,0.08)}
        .broken-img .glitch-line:nth-child(1){top:30%}
        .broken-img .glitch-line:nth-child(2){top:55%}
        .broken-img .glitch-line:nth-child(3){top:78%}
        .broken-img .error-code{font-size:28px;color:#555;font-family:"Courier New",monospace;letter-spacing:4px;position:relative;z-index:1}
        .broken-img .error-msg{font-size:12px;color:#666;margin-top:8px;font-family:"SimSun","宋体",serif;letter-spacing:2px;position:relative;z-index:1}
        .broken-img .error-sub{font-size:10px;color:#444;margin-top:4px;position:relative;z-index:1}
        .broken-img::after{content:'';position:absolute;top:0;left:0;width:100%;height:100%;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.1) 2px,rgba(0,0,0,0.1) 4px);pointer-events:none}
        .cta-section{text-align:center;padding:20px 16px 30px;background:#fff;margin-top:10px}
        .cta-btn{display:inline-block;padding:14px 40px;background:#000;color:#fff;font-size:16px;font-weight:600;border-radius:6px;letter-spacing:2px;cursor:pointer;border:none;transition:all .3s}
        .cta-btn:hover{background:#c44;transform:scale(1.03);box-shadow:0 4px 15px rgba(200,68,68,.3)}
        .cta-hint{font-size:11px;color:#999;margin-top:10px}
        .read-bar{text-align:center;font-size:11px;color:#999;padding:10px 0;background:#fff;border-top:1px solid #e5e5e5}
        .read-bar span{margin:0 8px}
        #gameContainer{display:none;width:100%;min-height:100vh;color:#aaa;font-family:"SimSun","宋体",monospace;font-size:13px;line-height:1.8;padding:30px;max-width:1100px;margin:0 auto;background:#0a0a0a}
        body.game-mode #gameContainer{display:block}
        #gameContainer.layer2{background:#000080;color:#fff;font-family:"MS Sans Serif","SimSun",sans-serif;font-size:12px;margin:0;padding:20px;max-width:100%}
        #gameContainer.layer3{background:#000;color:#0f0;font-family:"Courier New",monospace;font-size:11px}
        .page{display:none;min-height:520px;padding:10px;position:relative}
        .page.active{display:block}
        .line{margin:20px 0;height:1px;background:#222}
        .mode-select{margin-top:50px;text-align:center;z-index:99999}
        .mode-btn{display:inline-block;margin:20px;padding:15px 30px;border:1px solid #444;cursor:pointer;background:rgba(10,10,10,0.9);transition:all .3s;user-select:none}
        .mode-btn:hover{border-color:#c44;color:#c44;transform:scale(1.05);box-shadow:0 0 10px rgba(200,68,68,0.5)}
        #gameContainer input{background:#111;border:1px solid #444;color:#aaa;padding:4px 8px;outline:none;font-size:13px}
        #gameContainer input:focus{border-color:#c44}
        #gameContainer button{background:#222;color:#888;border:1px solid #555;padding:3px 10px;cursor:pointer;margin-left:8px}
        #gameContainer button:hover{color:#c44;border-color:#c44}
        .nav{margin-bottom:20px;padding-bottom:10px;border-bottom:1px solid #333}
        .nav a,.page a{color:#777;text-decoration:none;margin-right:15px;cursor:pointer;display:inline-block}
        .nav a:hover,.page a:hover{color:#c44}
        .log-item{margin:12px 0;padding-left:10px;border-left:1px solid #444}
        .query-box{margin:20px 0;padding:15px;border:1px solid #333;background:#0f0f0f}
        .hide-link{color:#0a0a0a;cursor:pointer;text-decoration:none;transition:color 2s}
        .hide-link:hover{color:#c22;text-shadow:0 0 5px #ff4444}
        .pwd-box{margin-top:20px;padding:12px;border:1px dashed #333;display:none}
        .tip{margin-top:40px;font-size:11px;color:#444;display:none}
        .easy-mode .tip{display:block}
        .obscured{color:#222;background:#1a1a1a;padding:0 3px;letter-spacing:2px;cursor:pointer;transition:all .5s;user-select:none}
        .obscured:hover{color:#c44;background:#2a1a1a}
        .obscured.revealed{background:transparent;color:#c44;letter-spacing:0;cursor:default;animation:revealGlow 1s ease-out}
        @keyframes revealGlow{0%{text-shadow:0 0 8px #f00,0 0 15px #c00}100%{text-shadow:none}}
        .copyright{text-align:center;font-size:10px;color:#444;margin-top:60px;padding-top:20px;border-top:1px dashed #222}
        .watermark{position:fixed;bottom:5px;right:10px;font-size:9px;color:#1a1a1a;z-index:9999;pointer-events:none}
        .noise,.scanline,.crt-vignette,.signal-interference{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:-1}
        .noise{background:repeating-linear-gradient(0deg,rgba(0,0,0,.03) 0px,rgba(255,255,255,.03) 1px,rgba(0,0,0,.03) 2px),repeating-linear-gradient(90deg,rgba(0,0,0,.02) 0px,rgba(255,255,255,.02) 1px,rgba(0,0,0,.02) 2px);animation:noise .2s infinite}
        .scanline{height:2px;background:rgba(255,255,255,.1);animation:scanline 6s linear infinite}
        .crt-vignette{background:radial-gradient(ellipse at center,rgba(0,0,0,0) 0%,rgba(0,0,0,.3) 100%)}
        .signal-interference{background:transparent;animation:signalInterference 20s infinite}
        .switch-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(255,255,255,.8);z-index:9999;pointer-events:all;animation:switchFlicker .3s ease-out forwards}
        @keyframes switchFlicker{0%{opacity:0;background:#fff}20%{opacity:1;background:#fff}40%{opacity:.8;background:#000}60%{opacity:.2;background:#fff}100%{opacity:0;background:#000}}
        .red-flash{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(200,0,0,0.3);z-index:100000;pointer-events:none;animation:flashRed .6s ease-out forwards}
        @keyframes flashRed{0%{opacity:0}15%{opacity:1}30%{opacity:.6}45%{opacity:.9}60%{opacity:.2}100%{opacity:0}}
        @keyframes noise{0%{background-position:0 0}100%{background-position:100px 100px}}
        @keyframes scanline{0%{transform:translateY(-100%)}100%{transform:translateY(100vh)}}
        @keyframes signalInterference{0%,90%,100%{opacity:0}91%{opacity:.1;background:#fff}92%{opacity:0}93%{opacity:.05;background:#000}94%{opacity:0}}
        @keyframes blink{0%,100%{opacity:1}50%{opacity:0}}
        .welcome-banner{text-align:center;padding:8px 0;margin-bottom:15px;color:#8a7a6a;font-size:14px;letter-spacing:3px;border-bottom:1px solid #2a2a2a;animation:bannerFade 6s infinite ease-in-out;font-family:"SimSun","宋体",serif}
        @keyframes bannerFade{0%,100%{opacity:.7;color:#8a7a6a}50%{opacity:1;color:#a8947a}}
        .layer2 .window{background:#c0c0c0;color:#000;border:2px outset #fff;margin:0 auto;width:900px;position:relative}
        .layer2 .window-title{background:linear-gradient(90deg,#000080,#1084d0);color:#fff;padding:2px 4px;font-weight:bold;display:flex;justify-content:space-between;align-items:center}
        .layer2 .window-buttons{display:flex;gap:2px}
        .layer2 .window-btn{width:16px;height:14px;background:#c0c0c0;border:2px outset #fff;font-size:10px;text-align:center;line-height:10px;cursor:pointer}
        .layer2 .window-content{padding:10px;background:#c0c0c0;min-height:450px}
        .layer2 .win98-btn{background:#c0c0c0;border:2px outset #fff;padding:2px 10px;cursor:pointer;font-size:12px}
        .layer2 .win98-btn:active{border:2px inset #808080}
        .layer2 .tab-bar{display:flex;border-bottom:2px inset #808080;margin-bottom:10px}
        .layer2 .tab{background:#c0c0c0;border:2px outset #fff;border-bottom:none;padding:2px 10px;margin-right:2px;cursor:pointer}
        .layer2 .tab.active{background:#c0c0c0;border-bottom:2px solid #c0c0c0;margin-bottom:-2px}
        .layer2 .tab-content{display:none}
        .layer2 .tab-content.active{display:block}
        .layer2 .log-item{border-left:1px solid #808080;color:#000}
        .layer2 .line{background:#808080;height:2px;border:1px inset #fff}
        .layer2 input,.layer2 textarea{background:#fff;border:2px inset #808080;color:#000;padding:2px 4px}
        .layer2 .nav a{color:#00f;text-decoration:underline}
        .layer2 .nav a:hover{color:#f00}
        .layer2 .red-warning{color:#f00;animation:blink 1s infinite}
        .layer2 .corrupted{color:#808080;text-decoration:line-through}
        .layer2 .glitch-text{animation:glitch 2s infinite}
        @keyframes glitch{0%,100%{transform:translate(0)}20%{transform:translate(-2px,2px)}40%{transform:translate(-2px,-2px)}60%{transform:translate(2px,2px)}80%{transform:translate(2px,-2px)}}
        .layer2 .noise{opacity:.3}
        .layer2 .scanline{opacity:.5}
        .layer2 .hide-link{color:#c0c0c0}
        .layer2 .hide-link:hover{color:#f00}
        .search-box{margin:8px 0;display:flex;align-items:center;gap:5px;padding:4px;background:#c0c0c0;border:2px inset #808080}
        .search-box input{background:#fff;border:2px inset #808080;padding:2px 5px;flex:1;color:#000}
        .search-box button{background:#c0c0c0;border:2px outset #fff;padding:2px 10px;cursor:pointer;color:#000;font-size:12px}
        .search-results{margin-top:5px;border:2px inset #808080;padding:8px;background:#fff;color:#000;max-height:200px;overflow-y:auto;display:none}
        .search-results .result-item{border-bottom:1px solid #808080;padding:4px 0;font-size:11px}
        .layer3 .log-item{border-left:1px solid #0f0}
        .layer3 .line{background:#0f0;animation:flicker .5s infinite}
        .layer3 .nav a{color:#00f;text-decoration:underline;animation:flicker 2s infinite}
        .layer3 .nav a:hover{color:#f00}
        .blink{animation:blink .5s infinite}
        .layer3 .noise{opacity:.9}
        .layer3 .scanline{animation:scanline 1s linear infinite;opacity:1}
        .layer3 .signal-interference{animation:signalInterference 3s infinite}
        .layer3 .distort{animation:distort 1s infinite}
        @keyframes distort{0%,100%{letter-spacing:0}50%{letter-spacing:2px}}
        .layer2-modal-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.3);z-index:10000;display:flex;align-items:center;justify-content:center}
        .layer2-modal{background:#c0c0c0;border:2px outset #fff;width:350px;box-shadow:2px 2px 10px rgba(0,0,0,.5)}
        .layer2-modal .modal-title{background:linear-gradient(90deg,#000080,#1084d0);color:#fff;padding:2px 5px;font-weight:bold;display:flex;justify-content:space-between;align-items:center}
        .layer2-modal .modal-body{padding:20px;text-align:center;font-size:12px;color:#000}
        .layer2-modal .modal-btn{background:#c0c0c0;border:2px outset #fff;padding:3px 20px;cursor:pointer;margin:10px auto 15px;display:block;font-size:12px;color:#000}
        .layer2-modal .window-btn{width:16px;height:14px;background:#c0c0c0;border:2px outset #fff;font-size:10px;text-align:center;line-height:10px;cursor:pointer}
        .ghost-text{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);font-size:48px;color:rgba(255,255,255,0);font-family:"SimSun","宋体",serif;text-shadow:0 0 20px rgba(255,255,255,.2);z-index:100000;pointer-events:none;animation:ghostAppear 8s forwards;white-space:nowrap}
        @keyframes ghostAppear{0%{color:rgba(255,255,255,0);text-shadow:0 0 20px rgba(255,255,255,0)}30%{color:rgba(255,255,255,.1);text-shadow:0 0 30px rgba(255,255,255,.3)}60%{color:rgba(255,255,255,.3);text-shadow:0 0 40px rgba(255,255,255,.5)}100%{color:rgba(255,255,255,.8);text-shadow:0 0 50px rgba(255,255,255,.8)}}
        .fragment{background:#d4d0c8;border:1px inset #808080;padding:4px 8px;font-family:"Courier New",monospace;font-size:11px;color:#333;margin:4px 0;word-break:break-all}
        #systemShutdown{position:fixed;top:0;left:0;width:100%;height:100%;background:#000;z-index:99999;display:none;text-align:center;padding-top:200px;color:#fff;font-size:20px;animation:shutdownFlicker .2s infinite}
        @keyframes shutdownFlicker{0%,100%{opacity:1}50%{opacity:.5}}
        .terminal{cursor:text;min-height:350px;background:#000;color:#0f0;font-family:"Courier New",monospace;font-size:11px;padding:10px;border:1px solid #0f0;overflow-y:auto;max-height:500px}
        .terminal .output{white-space:pre-wrap;margin:2px 0;word-break:break-all}
        .terminal .input-line{display:flex;align-items:center}
        .terminal .prompt{color:#0f0;margin-right:5px;white-space:nowrap}
        .terminal input{background:transparent;border:none;color:#0f0;font-family:inherit;font-size:inherit;outline:none;flex:1;padding:0;margin:0;caret-color:#0f0}
        .terminal .error{color:#f00}
        .terminal .warn{color:#ff0}
        .terminal .info{color:#0af}
    </style>
</head>
<body>
    <div id="wechatShell">
        <div class="mp-header"><div class="mp-name">锦华苑物业服务中心</div><div class="mp-meta">官方认证账号 · 服务小区业主 · 成立于2005年</div></div>
        <div class="article-card">
            <div class="article-title">关于近期小区异常情况的统一说明与温馨提示</div>
            <div class="article-meta"><span>锦华苑物业服务中心</span><span>2018年7月15日 04:27</span><span>阅读 10万+</span></div>
            <div class="article-content">
                <p>尊敬的各位业主：</p>
                <p>近期，物业服务中心接到部分业主反馈，称小区内出现一些<span class="highlight">无法解释的现象</span>。对此，物业高度重视，已安排专人排查。</p>
                <p>经初步检查，所有监控设备运行正常。目前<span class="highlight">未发现任何安全隐患</span>。</p>
                <div class="broken-img">
                    <div class="glitch-line"></div><div class="glitch-line"></div><div class="glitch-line"></div>
                    <div class="error-code">ERR_0x03F7</div>
                    <div class="error-msg">图像数据损坏 · 无法渲染</div>
                    <div class="error-sub">[ 监控系统运行截图 ]</div>
                </div>
                <p>关于部分业主讨论的<span class="obscured-wx" data-reveal="乱葬岗">▇▇▇</span>话题，请勿传播未经证实的言论。</p>
                <div class="quote-box"><strong>业主留言摘选：</strong><br>"我家的钥匙明明放在桌上，早上却在脚垫上找到了。"<br>——3-201 李女士<br><br>"我奶奶说这里以前是<span class="obscured-wx" data-reveal="乱葬岗">▇▇</span>岗，挖出过<span class="obscured-wx" data-reveal="地藏菩萨">▇▇▇▇</span>的石像。"<br>——匿名业主</div>
                <p>保安队长刘长福已加强巡逻。陈默师傅<span class="highlight">24小时在岗</span>。</p>
                <p>如需帮助请拨打：<strong>027-8788XXXX</strong>，或前往珞喻路237号地下机房。</p>
                <p style="text-align:right;color:#999;">锦华苑物业服务中心<br>2018年7月15日</p>
            </div>
        </div>
        <div class="cta-section"><button class="cta-btn" onclick="enterGame()">进入监控系统</button><p class="cta-hint">临时访客通道</p></div>
        <div class="read-bar"><span>👍 1.2万</span><span>💬 487</span><span>⭐ 收藏</span><span>↗ 分享</span></div>
    </div>
    <div id="gameContainer">
        <div class="noise"></div><div class="scanline"></div><div class="crt-vignette"></div><div class="signal-interference"></div>
        <div class="watermark">SESSION: 20180715-042719 | IP: 192.168.1.100 | 监控中</div>
        <div id="systemShutdown">系统已强制关闭<br><br><span style="font-size:14px;">请刷新页面重新开始</span></div>
        <div id="page0" class="page active"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><h1>锦华苑小区监控系统</h1><div class="line"></div><p style="text-align:center;">请选择登录通道</p><div class="mode-select"><div class="mode-btn" onclick="startGame('easy')">临时访客通道<br><span style="font-size:11px;color:#666;">系统自动提供基础引导</span></div><div class="mode-btn" onclick="startGame('normal')">内部员工通道<br><span style="font-size:11px;color:#666;">纯原生系统，无任何引导</span></div></div><div class="line"></div><p style="text-align:center;font-size:11px;color:#555;">锦华苑小区建成于2005年 | 地址：武汉市洪山区珞喻路237号</p><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page1" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><h1>锦华苑小区监控系统</h1><div class="line"></div><p>系统版本：2018.07.15</p><p>服务器状态：离线模式，本地缓存运行</p><p>最后登录时间：2018-07-15 04:27:19</p><p style="font-size:10px;color:#333;">当前会话ID：042719 | 登录IP：192.168.1.100</p><div class="line"></div><p>请输入管理员密码登录系统：</p><input type="password" id="loginPwd" placeholder="输入密码"><button id="loginBtn">登录</button><p id="loginTip" style="margin-top:10px;"></p><div class="tip">提示：密码为小区建成年份</div><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page2" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="3">值班日志</a><a href="javascript:void(0)" class="navHome" data-page="10">监控录像</a><a href="javascript:void(0)" class="navHome" data-page="20">业主留言</a><a href="javascript:void(0)" class="navHome" data-page="28">员工档案</a></div><h1>锦华苑监控系统 · 主页</h1><div class="line"></div><p>欢迎使用锦华苑小区监控管理系统</p><p>当前在线用户：管理员</p><p>系统运行时长：4748天</p><p style="font-size:10px;color:#333;">当前会话已被记录。异常操作将被上报。</p><div class="query-box"><h3>设备编号查询</h3><p>输入4位设备编号，查询对应设备信息及记录：</p><input type="text" id="queryInput" placeholder="输入4位编号"><button id="queryBtn">查询</button><div id="queryResult" style="margin-top:15px;padding:10px;border:1px solid #444;display:none;"></div></div><div class="line"></div><p>系统公告：</p><div class="log-item">2018-07-10 14:30:00 近期小区内出现个别业主反映异常情况，引发不必要的恐慌。请各位业主相信科学，不要轻信谣言。</div><div class="log-item">2018-06-22 09:00:00 3号楼2单元电梯（编号：0622）故障，已联系维修人员。</div><div class="log-item">2018-05-15 10:00:00 小区绿化带修剪完成，请业主注意避让。</div><div class="log-item">2018-04-01 08:00:00 物业费缴纳通知已张贴，请未缴费业主尽快办理。</div><div class="log-item">2018-03-10 11:00:00 南门门禁升级完成，请携带门禁卡更新。</div><div class="log-item">2018-02-14 09:00:00 春节值班表公布，刘长福、陈默负责除夕至初六夜班。</div><div class="log-item">2018-01-05 14:00:00 水泵房例行维护完成，5号楼水压恢复正常。</div><div class="line"></div><div class="tip">提示：系统中所有设备都有唯一4位编号，找到编号即可查询详细记录</div><p class="hide-link" id="layer2Link">系统维护入口</p><div class="pwd-box" id="layer2PwdBox"><p>请输入6位维护权限密码：</p><input type="text" id="layer2Pwd" placeholder="输入密码"><button id="layer2Btn">确认</button><p id="layer2Tip" style="margin-top:10px;"></p></div><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page3" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="10">监控录像</a><a href="javascript:void(0)" class="navHome" data-page="20">业主留言</a><a href="javascript:void(0)" class="navHome" data-page="28">员工档案</a></div><h1>值班日志 · 2018年7月</h1><div class="line"></div><div class="log-item">2018-07-15 00:00-08:00 值班人：陈默（工号：0037）夜间巡逻正常。3号楼楼道灯（编号：0301）闪烁异常，已记录。凌晨4点，3-201李女士因害怕打电话求助，我在她家楼下陪同至天亮，期间未发现任何异常。</div><div class="log-item">2018-07-14 08:00-16:00 值班人：刘长福 白班正常。协助5-302业主搬运家具。</div><div class="log-item">2018-07-13 16:00-00:00 值班人：赵文彬 傍晚巡逻正常。晚10点接到2号楼业主投诉噪音，排查后发现是空调外机松动，已联系维修。</div><div class="log-item">2018-07-12 00:00-08:00 值班人：陈默 夜间巡逻时，2号楼1单元有业主反映听到敲门声，开门后无人。2-102孙女士反映猫眼有黑影晃动，检查后未见异常。<br><small style="color:#333;">孙女士说黑影有<span class="obscured" data-reveal="不是人形">▇▇▇▇</span>形状，疑似人形但比例不对。</small></div><div class="log-item">2018-07-11 08:00-16:00 值班人：刘长福 上午协助消防检查，灭火器全部合格。</div><div class="log-item">2018-07-10 16:00-00:00 值班人：赵文彬 傍晚有业主反映闻到异味，排查后发现是垃圾桶未及时清理。</div><div class="log-item">2018-07-09 00:00-08:00 值班人：陈默 夜间巡逻正常。凌晨2点地下车库有流浪猫叫声，已驱离。</div><div class="log-item">2018-07-08 08:00-16:00 值班人：刘长福 协助3-401业主修理门锁。</div><div class="log-item">2018-07-05 16:00-00:00 值班人：赵文彬 晚班正常。10点30分巡逻时发现5号楼门口有丢弃的快递包装，已清理。</div><div class="log-item">2018-07-02 00:00-08:00 值班人：陈默 巡逻正常。凌晨4点，3号楼楼道灯（编号：0301）再次闪烁。已记录。</div><div class="line"></div><a href="javascript:void(0)" class="pageLink" data-page="4">下一页</a><div class="tip">提示：注意记录中的设备编号和值班时间</div><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page4" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="10">监控录像</a><a href="javascript:void(0)" class="navHome" data-page="20">业主留言</a><a href="javascript:void(0)" class="navHome" data-page="28">员工档案</a></div><h1>值班日志 · 2018年6月</h1><div class="line"></div><div class="log-item">2018-06-28 00:00-08:00 值班人：陈默 凌晨3点，2号楼2单元有业主反映听到哭声，查看后未发现异常。</div><div class="log-item">2018-06-27 08:00-16:00 值班人：刘长福 东门岗亭空调维修完成。</div><div class="log-item">2018-06-26 16:00-00:00 值班人：赵文彬 晚班巡逻正常。检查各单元门禁，全部正常。</div><div class="log-item">2018-06-25 00:00-08:00 值班人：陈默 凌晨1点，监控室收到3号楼移动侦测报警，查看监控未发现异常。3号楼401室业主近期不在家，其信箱已满，已将信件暂存物业处。</div><div class="log-item">2018-06-24 08:00-16:00 值班人：刘长福 协助消防演练，全体保安参加。</div><div class="log-item">2018-06-20 16:00-00:00 值班人：赵文彬 协助寻找走失宠物狗，在2号楼地下室找到。</div><div class="log-item">2018-06-18 00:00-08:00 值班人：陈默 端午节假期，夜间巡逻正常。</div><div class="log-item">2018-06-15 08:00-16:00 值班人：刘长福 南门快递代收点整理完毕。</div><div class="log-item">2018-06-10 16:00-00:00 值班人：赵文彬 晚班正常。提醒业主防火。</div><div class="log-item">2018-06-05 00:00-08:00 值班人：陈默 巡逻正常。0301楼道灯偶有闪烁。</div><div class="line"></div><a href="javascript:void(0)" class="pageLink" data-page="3">上一页</a> | <a href="javascript:void(0)" class="pageLink" data-page="5">更早记录</a><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page5" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="pageLink" data-page="4">返回上月</a></div><h1>值班日志 · 2017年12月（节选）</h1><div class="line"></div><div class="log-item">2017-12-25 00:00-08:00 值班人：陈默 凌晨2点，接业主投诉1号楼有异响。巡逻路线：从物业中心出发，沿主干道至1号楼102室。现场未发现异常。</div><div class="log-item">2017-12-24 08:00-16:00 值班人：刘长福 平安夜，彩灯布置完成。</div><div class="log-item">2017-12-20 16:00-00:00 值班人：赵文彬 协助4-201业主修理电路。</div><div class="log-item">2017-12-15 00:00-08:00 值班人：陈默 巡逻正常。各楼道供暖正常。</div><div class="line"></div><a href="javascript:void(0)" class="pageLink" data-page="4">返回</a><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page10" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="3">值班日志</a><a href="javascript:void(0)" class="navHome" data-page="20">业主留言</a><a href="javascript:void(0)" class="navHome" data-page="28">员工档案</a></div><h1>监控录像 · 2018年7月</h1><div class="line"></div><p>1号楼监控：</p><div class="log-item">2018-07-14 23:45:17 1号楼2层楼道（编号：0102）运行稳定，画面清晰，无异常。</div><div class="log-item">2018-07-12 01:20:10 1号楼4层楼道（编号：0104）运行正常。</div><div class="log-item">2018-07-10 22:15:30 1号楼1层大厅（编号：0101）运行正常。</div><div class="line"></div><p>2号楼监控：</p><div class="log-item">2018-07-15 03:05:21 2号楼1层楼道（编号：0201）有模糊白色影子贴着墙根飘过，速度极快，无法辨认形态。</div><div class="log-item">2018-07-12 00:30:12 2号楼4层楼道（编号：0204）运行正常。</div><div class="log-item">2018-07-10 21:00:44 2号楼2层楼道（编号：0202）运行正常。</div><div class="line"></div><a href="javascript:void(0)" class="pageLink" data-page="11">下一页</a><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page11" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="3">值班日志</a><a href="javascript:void(0)" class="navHome" data-page="20">业主留言</a><a href="javascript:void(0)" class="navHome" data-page="28">员工档案</a></div><h1>监控录像 · 2018年6月-7月</h1><div class="line"></div><p>3号楼监控：</p><div class="log-item">2018-07-14 21:25:48 3号楼2层楼道（编号：0302）有黑影从楼梯口闪过，身形模糊。</div><div class="log-item">2018-07-10 18:30:15 3号楼1层大厅（编号：0300）运行正常。</div><div class="log-item">2018-06-28 03:10:22 3号楼2层楼道（编号：0302）监控画面正常。</div><div class="log-item">2018-06-26 19:50:48 3号楼4层楼道（编号：0304）桌上的水杯自行移动到了地上，无人员活动记录。</div><div class="line"></div><p>5号楼监控：</p><div class="log-item">2018-07-14 23:15:27 5号楼2层楼道（编号：0502）环境安静，无异常。</div><div class="log-item">2018-07-12 00:45:33 5号楼4层楼道（编号：0504）画面出现5分钟雪花干扰，恢复后正常。</div><div class="line"></div><a href="javascript:void(0)" class="pageLink" data-page="10">上一页</a> | <a href="javascript:void(0)" class="pageLink" data-page="14">更早记录</a><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page14" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="11">返回上月</a></div><h1>监控录像 · 2015-2016年（节选）</h1><div class="line"></div><p>5号楼监控（2016年8月）：</p><div class="log-item">2016-08-20 22:45:00 5号楼花园（编号：0505）有女性在长椅上坐了约15分钟后起身离开。之后进入监控盲区。</div><div class="log-item">2016-08-18 20:00:12 5号楼1层大厅运行正常。</div><div class="line"></div><p>3号楼监控（2015年8月）：</p><div class="log-item">2015-08-15 23:30:00 3号楼消防通道口有女性在此处停留约5分钟后离开。</div><div class="line"></div><a href="javascript:void(0)" class="pageLink" data-page="11">返回</a><div class="tip">提示：本页底部有未归档记录</div><p class="hide-link" id="unfiledLink">未归档异常记录</p><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page15" class="page"><div class="nav"><a href="javascript:void(0)" class="pageLink" data-page="14">返回监控录像</a></div><h1>未归档异常记录</h1><div class="line"></div><div class="log-item">2018-06-22 02:30:00 3号楼2单元电梯（编号：0622）电梯无人呼叫自动运行至1层，门开后无人进入，10分钟后返回地下室。</div><div class="log-item">2018-06-22 02:45:00 3号楼2单元电梯再次自动运行至1层，门开后持续30秒，随后返回地下室。</div><div class="log-item">2016-08-21 01:00:00 5号楼花园（编号：0505）移动侦测报警，查看时信号中断。</div><div class="log-item">2015-08-16 02:00:00 3号楼消防通道（编号：0306）移动侦测报警，雪花干扰持续10分钟。</div><div class="line"></div><p style="color:#822;">上述异常均发生在相关人员失踪后24小时内...</p><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page20" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="3">值班日志</a><a href="javascript:void(0)" class="navHome" data-page="10">监控录像</a><a href="javascript:void(0)" class="navHome" data-page="28">员工档案</a></div><h1>业主留言板</h1><div class="line"></div><div class="log-item"><strong>楼主：3-201 李女士</strong> 2018-07-15 10:30 钥匙明明放在客厅桌上，早上在脚垫上找到了！感谢陈默师傅凌晨四点来帮我检查门窗！</div><div class="log-item" style="margin-left:20px;"><strong>回复：2-302 王阿姨</strong> 2018-07-15 10:40 我的剪刀也不见过，三天后又出现在餐桌上！</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 刘长福</strong> 2018-07-15 10:45 可能是记错地方了。</div><div class="log-item" style="margin-left:20px;"><strong>回复：匿名用户</strong> 2018-07-15 10:55 我奶奶说这小区以前是<span class="obscured" data-reveal="乱葬岗">▇▇</span>岗，动土挖出过<span class="obscured" data-reveal="地藏菩萨">▇▇▇▇</span>的石像。后来开发商送走了。</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 赵文彬</strong> 2018-07-15 11:00 请不要传播谣言。</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 陈默</strong> 2018-07-15 11:10 有什么问题随时找我，我24小时都在。</div><div class="line"></div><div class="log-item"><strong>楼主：4-102 赵先生</strong> 2018-06-15 14:20 拖把不见了！是谁拿的？</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 刘长福</strong> 2018-06-15 14:30 可能是保洁收走了。</div><div class="line"></div><div class="log-item"><strong>楼主：5-401 张先生</strong> 2018-05-10 21:15 晚上听到地下室有拖动东西的声音，持续好几个小时。</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 刘长福</strong> 2018-05-10 21:30 是我在整理杂物。</div><div class="line"></div><div class="log-item"><strong>楼主：1-501 吴女士</strong> 2018-03-22 09:00 有只黑猫在3号楼附近徘徊，眼睛是绿色的。</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 赵文彬</strong> 2018-03-22 09:15 已联系动物救助站。</div><div class="line"></div><div class="log-item"><strong>楼主：2-303 周先生</strong> 2017-11-08 16:40 停车位被占！车牌鄂A·87XXX。</div><div class="line"></div><div class="log-item"><strong>楼主：匿名用户</strong> 2017-10-15 00:10 有没有人认识以前的物业经理陈建国？我好像在小区里看到他了。</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 刘长福</strong> 2017-10-15 00:15 陈经理离职多年，你看错了。</div><div class="log-item" style="margin-left:20px;"><strong>回复：保安 陈默</strong> 2017-10-15 00:20 我从来没有见过他。</div><div class="line"></div><div class="log-item"><strong>楼主：3-301 钱奶奶</strong> 2017-08-20 08:00 我搬到这十三年了。以前珞喻路这一片是<span class="obscured" data-reveal="乱葬岗">▇▇▇</span>，后来建了小区。刚建好时出过事。我信佛，每天念<span class="obscured" data-reveal="往生咒">▇▇▇</span>，这么多年也没遇到怪事。年轻人别怕。</div><div class="line"></div><div class="log-item"><strong>楼主：4-201 杨先生</strong> 2016-12-10 11:00 表扬！保安赵文彬发现我忘关车窗，在车旁等到我回来。</div><div class="line"></div><div class="log-item"><strong>楼主：1-303 马女士</strong> 2016-05-20 19:30 电梯广告太丑了，能换吗？</div><div class="line"></div><div class="log-item"><strong>楼主：5-201 郑先生</strong> 2015-10-30 22:00 楼道灯老是忽明忽暗，是不是电路有问题？</div><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page28" class="page"><div class="welcome-banner">锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX</div><div class="nav"><a href="javascript:void(0)" class="navHome" data-page="2">系统主页</a><a href="javascript:void(0)" class="navHome" data-page="3">值班日志</a><a href="javascript:void(0)" class="navHome" data-page="10">监控录像</a><a href="javascript:void(0)" class="navHome" data-page="20">业主留言</a></div><h1>员工档案</h1><div class="line"></div><div class="log-item"><h3>刘长福（工号：0012）</h3><p>入职时间：2005年7月15日（小区建成当日入职）</p><p>工作表现：小区初代保安，为人忠厚老实，工作兢兢业业。多次获业主表扬。与前任物业经理共事多年。</p></div><div class="log-item"><h3>赵文彬（工号：0025）</h3><p>入职时间：2012年3月15日</p><p>工作表现：性格内向细心，工作认真负责。2016年因发现外墙隐患获物业表彰。无不良记录。</p></div><div class="log-item"><h3>陈默（工号：0037）</h3><p>入职时间：2015年8月10日</p><p>住址：小区地下室临时宿舍</p><p>工作表现：年轻肯干，主动承担后半夜值班，多次受到业主表扬。</p><p style="color:#333;">备注：面貌与已离职经理陈建国高度相似。入职前经历不详。工号0037此前持有者信息已删除。</p></div><div class="line"></div><div class="tip">提示：注意员工的入职时间和住址</div><p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page30" class="page">
        <div class="window">
        <div class="window-title"><span>锦华苑物业内部管理系统 v2.1 - 2005.09.01</span><div class="window-buttons"><div class="window-btn">_</div><div class="window-btn">□</div><div class="window-btn" id="closeLayer2">×</div></div></div>
        <div class="window-content">
        <div class="tab-bar" id="tabBar">
        <div class="tab active" data-tab="system">系统信息</div>
        <div class="tab" data-tab="logs">原始日志</div>
        <div class="tab" data-tab="personnel">人员档案</div>
        <div class="tab" data-tab="finance">财务记录</div>
        <div class="tab" data-tab="incidents">事件记录</div>
        <div class="tab" data-tab="deleted">已删除文件</div>
        </div>
        <div class="search-box"><span>系统搜索：</span><input type="text" id="searchInput" placeholder="输入关键词（多词用空格分隔）"><button id="searchBtn">查询</button></div>
        <div class="search-results" id="searchResults"></div>
        <div id="tab-system" class="tab-content active">
        <p><strong>系统版本：</strong> v2.1 2005.09.01</p><p><strong>服务器IP：</strong> 192.168.1.100</p><p><strong>最后备份时间：</strong> 2015年8月9日 23:59:59</p>
        <p><strong>数据库状态：</strong> <span class="corrupted">部分数据损坏</span></p><p><strong>当前用户：</strong> 维护员-临时权限</p>
        <p><strong>系统运行时间：</strong> <span class="glitch-text">4748天 04:27:19</span></p>
        <p style="color:#333;font-size:10px;">监控架构：16个摄像头覆盖5栋楼。巡逻坐标记录规范：北纬取秒数，东经取秒数。按时间顺序排列。</p><div class="line"></div>
        <p class="hide-link" id="layer3Link">高级权限入口</p>
        <div class="pwd-box" id="layer3PwdBox"><p>请输入12位服务器管理员密码：</p><input type="text" id="layer3Pwd" placeholder="输入12位密码"><button class="win98-btn" id="layer3Btn">确认</button><p id="layer3Tip" style="margin-top:10px;"></p></div>
        </div>
        <div id="tab-logs" class="tab-content">
        <h3>设备原始运行日志（未篡改版本）</h3><div class="line"></div>
        <div class="log-item">2018-07-15 04:27:19 管理员登录<br><small>IP地址：192.168.1.100</small></div>
        <div class="log-item">2018-07-12 00:40:00 5号楼4层监控（编号：0504）运行正常。<span class="corrupted">记录已被编辑</span><br><small>编辑人：系统管理员 编辑时间：2018-07-12 06:15:32</small></div>
        <div class="log-item">2018-06-22 02:30:00 3号楼2单元电梯（编号：0622）被IC卡手动呼叫至1层，持卡人：系统管理员</div>
        <div class="log-item">2018-06-22 02:45:00 3号楼2单元电梯 运行至地下室，停留15分钟后返回1层</div>
        <div class="log-item">2017-12-25 02:00:00 1号楼102室移动侦测报警。处理人：陈默。备注：业主称未发现异常。</div>
        <div class="log-item">2016-08-20 22:45:00 5号楼花园（编号：0505）移动侦测。画面显示一女性在长椅上停留。之后进入监控盲区。</div>
        <div class="log-item">2015-08-15 23:30:00 3号楼消防通道移动侦测。一女性在此处停留约5分钟。身份：疑似3-201业主王芳。</div>
        <div class="log-item">2005-07-15 00:00:00 系统初始化完成<br><small>管理员：陈建国</small></div>
        <div class="log-item">2005-07-14 23:59:59 系统时间同步<br><small>同步源：未知</small></div>
        </div>
        <div id="tab-personnel" class="tab-content">
        <h3>完整人员档案（含离职人员）</h3><div class="line"></div>
        <div class="log-item"><h4>陈建国（工号：0001）</h4><p>职位：原物业经理</p><p>入职：2005.7.15 | 离职：2015.8.10</p><p>备注：2005.7.20精神失常。家属信息加密。</p></div>
        <div class="log-item"><h4>王秀莲（工号：0007）</h4><p>职位：保洁员</p><p>入职：2005.7.15 | 离职：2005.7.20（意外身亡）</p></div>
        <div class="log-item"><h4>刘长福（工号：0012）</h4><p>职位：保安队长</p><p>入职：2005.7.15至今</p><p>备注：多次修改日志。</p></div>
        <div class="log-item"><h4>赵文彬（工号：0025）</h4><p>职位：保安</p><p>入职：2012.3.15至今</p></div>
        <div class="log-item"><h4>陈默（工号：0037）</h4><p>职位：保安</p><p>入职：2015.8.10至今，住地下室</p><p>备注：与陈建国面貌相似。此工号前持有者数据删除。</p></div>
        <div class="log-item"><h4>李建国（工号：0018）</h4><p>职位：维修工</p><p>入职：2006.5.10 | 离职：2011.9.30（退休）</p></div>
        <div class="log-item"><h4>张翠花（工号：0021）</h4><p>职位：保洁员</p><p>入职：2008.3.1 | 离职：2014.6.15（辞职）</p></div>
        </div>
        <div id="tab-finance" class="tab-content">
        <h3>财务支出记录（2005-2018）</h3><div class="line"></div>
        <div class="log-item"><h4>2005年7月</h4><p>精神鉴定费：8000元 | 地下室加固：45000元</p></div>
        <div class="log-item"><h4>2006年</h4><p>办公用品：2300元 | 电梯年检：5500元 | 绿化补种：4200元</p></div>
        <div class="log-item"><h4>2007年</h4><p>监控维修：12000元 | 消防器材更换：6800元</p></div>
        <div class="log-item"><h4>2008年</h4><p>大门改造：35000元 | 春节灯饰：5000元</p></div>
        <div class="log-item"><h4>2010年</h4><p>水泵更换：19500元 | 外墙清洗：8000元</p></div>
        <div class="log-item"><h4>2012年</h4><p>门禁系统安装：42000元 | 保安制服：3600元</p></div>
        <div class="log-item"><h4>2014年</h4><p>地下室排水维修：15000元 | 绿化改造：22000元</p></div>
        <div class="log-item"><h4>2015年8月</h4><p>治疗费：15000元（精神卫生中心）</p></div>
        <div class="log-item"><h4>2016年8月</h4><p>台风后外墙修补：18000元 | 水泵更换：9500元</p></div>
        <div class="log-item"><h4>2017年12月</h4><p>年终奖：15000元 | 监控设备更新：22000元</p></div>
        <div class="log-item"><h4>2018年6月</h4><p>地下室维修：20000元 | 电梯检修：8500元</p></div>
        <div class="log-item"><h4>2018年7月工资</h4><p>刘长福3500 | 赵文彬3200 | 陈默3200 | 特殊支出5000（加密）</p></div>
        </div>
        <div id="tab-incidents" class="tab-content">
        <h3>未公开事件记录</h3><div class="line"></div>
        <div class="log-item"><h4>2005-001</h4><p>2005.7.20 王秀莲拆迁身亡。处理人：陈建国。</p></div>
        <div class="log-item"><h4>2012-003</h4><p>2012.3.20 保安赵文彬发现消防通道门锁损坏并上报。</p></div>
        <div class="log-item"><h4>2014-007</h4><p>2014.6.15 5号楼地下室水泵故障，停水3天。</p></div>
        <div class="log-item"><h4>2015-003</h4><p>2015.8.15 业主王芳失踪。处理人：刘长福。最后目击地点：3号楼消防通道。</p></div>
        <div class="log-item"><h4>2016-003</h4><p>2016.8.20 业主张丽失踪。处理人：赵文彬。最后目击地点：5号楼花园。</p></div>
        <div class="log-item"><h4>2016-005</h4><p>2016.3.12 刘长福处理醉酒业主纠纷受轻伤。</p></div>
        <div class="log-item"><h4>2017-004</h4><p>2017.12.25 业主刘敏失踪。处理人：陈默。最后目击地点：1号楼102室。</p></div>
        <div class="log-item"><h4>2017-009</h4><p>2017.5.8 赵文彬救助受伤流浪猫。</p></div>
        <div class="log-item"><h4>2018-002</h4><p>2018.1.15 赵文彬夜班听到异常响动，实为垃圾桶被风刮倒。</p></div>
        <div class="log-item"><h4>2018-004</h4><p>2018.4.3 刘长福陪同迷路老人回家。</p></div>
        </div>
        <div id="tab-deleted" class="tab-content">
        <h3>已删除文件（部分恢复）</h3><div class="line"></div>
        <div class="log-item"><h4>diary_20050720.txt</h4><p>恢复率37%</p><div class="fragment">我■故意■■我只是想■■她■■为什么不■■妈妈</div></div>
        <div class="log-item"><h4>note_20150810.txt</h4><p>恢复率42%</p><div class="fragment">今天■代替■■来上班■从今天起■我就是■■</div></div>
        <div class="log-item"><h4>system_log.txt</h4><p>恢复率61%</p><div class="fragment">■■来了■■终于■■了</div></div>
        </div>
        </div></div>
        <p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
        <div id="page50" class="page">
        <p style="color:#0f0;font-size:14px;text-align:center;">锦华苑核心终端 v3.0</p>
        <div class="terminal" id="terminal">
        <div class="output" style="color:#0af;">系统启动中...</div>
        <div class="output" style="color:#0af;">数据库连接：成功</div>
        <div class="output" style="color:#0af;">用户验证：维护员-临时权限</div>
        <div class="output">---</div>
        <div class="output">输入 HELP 获取命令列表</div>
        <div class="output">注意：当前会话已被记录</div>
        <div class="output">---</div>
        <div id="terminalOutput"></div>
        <div class="input-line"><span class="prompt">></span><input type="text" id="terminalInput" autofocus></div>
        </div>
        <p class="copyright">Copyright © 锦华苑小区监控系统 2005-2018 日志归档专用</p></div>
    </div>
    <script>
    function enterGame(){document.body.classList.add('game-mode');window.scrollTo(0,0);initAudio();showPage(0);}
    let audioCtx=null,noiseNode,lfoNode,gainNode,isAudioStarted=!1;
    function initAudio(){if(isAudioStarted)return;try{audioCtx=new(window.AudioContext||window.webkitAudioContext)();const e=2*audioCtx.sampleRate,t=audioCtx.createBuffer(1,e,audioCtx.sampleRate),o=t.getChannelData(0);for(let i=0;i<e;i++)o[i]=2*Math.random()-1;noiseNode=audioCtx.createBufferSource();noiseNode.buffer=t;noiseNode.loop=!0;lfoNode=audioCtx.createOscillator();lfoNode.type='sine';lfoNode.frequency.value=60;gainNode=audioCtx.createGain();gainNode.gain.value=0;const n=audioCtx.createGain();n.gain.value=.15;noiseNode.connect(n);n.connect(gainNode);const a=audioCtx.createGain();a.gain.value=.3;lfoNode.connect(a);a.connect(gainNode);gainNode.connect(audioCtx.destination);noiseNode.start();lfoNode.start();gainNode.gain.linearRampToValueAtTime(.04,audioCtx.currentTime+3);isAudioStarted=!0}catch(e){console.log(e)}}
    function stopAudio(){if(!audioCtx)return;gainNode.gain.linearRampToValueAtTime(0,audioCtx.currentTime+.5);setTimeout(()=>{noiseNode&&noiseNode.stop();lfoNode&&lfoNode.stop();audioCtx.close();isAudioStarted=!1},600)}
    function playBeep(){if(!audioCtx)return;const e=audioCtx.createOscillator(),t=audioCtx.createGain();e.type='square';e.frequency.value=800;t.gain.value=.1;e.connect(t);t.connect(audioCtx.destination);e.start();t.gain.linearRampToValueAtTime(0,audioCtx.currentTime+.08);e.stop(audioCtx.currentTime+.1)}
    function playRevealSound(){if(!audioCtx)return;const e=audioCtx.currentTime,t=audioCtx.createOscillator(),o=audioCtx.createOscillator(),n=audioCtx.createGain();t.type='sawtooth';o.type='sawtooth';t.frequency.value=80;o.frequency.value=120;n.gain.value=.15;t.connect(n);o.connect(n);n.connect(audioCtx.destination);t.start(e);o.start(e);t.frequency.linearRampToValueAtTime(40,e+.5);o.frequency.linearRampToValueAtTime(60,e+.5);n.gain.linearRampToValueAtTime(0,e+.6);t.stop(e+.6);o.stop(e+.6)}
    document.addEventListener('click',function(e){const t=e.target.closest('button,.mode-btn,.win98-btn,.tab,.nav a,.page a,.hide-link,.window-btn,.modal-btn');if(t&&!e.target.classList.contains('obscured'))playBeep()});
    document.addEventListener('click',function(e){if((e.target.classList.contains('obscured')||e.target.classList.contains('obscured-wx'))&&!e.target.classList.contains('revealed')){const t=e.target,o=t.getAttribute('data-reveal');if(o){playRevealSound();const e=document.createElement('div');e.className='red-flash';document.body.appendChild(e);e.addEventListener('animationend',()=>e.remove());t.textContent=o;t.classList.add('revealed')}}});
    function showPage(e){document.querySelectorAll('#gameContainer .page').forEach(e=>e.classList.remove('active'));const t=document.getElementById('page'+e);if(t){t.classList.add('active');!function(e){if(!e)return;const t=e.id;if(t==='page30'||t==='page50'||t==='page0')return;if(e.querySelector('.welcome-banner'))return;const o=document.createElement('div');o.className='welcome-banner';o.textContent='锦华苑物业 · 欢迎业主回家 · 24小时服务热线：027-8788XXXX';e.insertBefore(o,e.firstChild)}(t)}e!==30&&(clearModalSchedule(),document.getElementById('gameContainer').className='');e===50&&(document.getElementById('gameContainer').className='layer3')}
    function showPageWithEffect(e){const t=document.createElement('div');t.className='switch-overlay';document.getElementById('gameContainer').appendChild(t);t.addEventListener('animationend',()=>{t.remove();showPage(e)})}
    function startGame(e){showPageWithEffect(1);'easy'===e&&document.getElementById('gameContainer').classList.add('easy-mode')}
    document.getElementById('loginBtn').addEventListener('click',function(){'2005'===document.getElementById('loginPwd').value?(showPageWithEffect(2),document.getElementById('loginTip').innerText='登录成功'):document.getElementById('loginTip').innerText='密码错误！'});
    document.querySelectorAll('.navHome').forEach(e=>e.addEventListener('click',()=>showPage(e.dataset.page)));
    document.querySelectorAll('.pageLink').forEach(e=>e.addEventListener('click',()=>showPage(e.dataset.page)));
    document.getElementById('unfiledLink').addEventListener('click',()=>showPage(15));
    document.getElementById('layer2Link').addEventListener('click',()=>{document.getElementById('layer2PwdBox').style.display='block'});
    document.getElementById('layer2Btn').addEventListener('click',()=>{if('200509'===document.getElementById('layer2Pwd').value){showPageWithEffect(30);document.getElementById('gameContainer').className='layer2';createCountdownModal()}});
    document.getElementById('closeLayer2').addEventListener('click',()=>{clearModalSchedule();showPage(2);document.getElementById('gameContainer').className=''});
    const deviceDB={'0622':'设备编号：0622\n设备：3号楼2单元电梯\n状态：故障，存在异常自动运行记录','0301':'设备编号：0301\n设备：3号楼楼道灯\n状态：闪烁异常','0102':'设备编号：0102\n设备：1号楼2层楼道监控\n状态：运行正常','0104':'设备编号：0104\n设备：1号楼4层楼道监控\n状态：运行正常','0201':'设备编号：0201\n设备：2号楼1层楼道监控\n状态：偶有模糊白影','0204':'设备编号：0204\n设备：2号楼4层楼道监控\n状态：运行正常','0302':'设备编号：0302\n设备：3号楼2层楼道监控\n状态：曾捕捉到不明黑影','0304':'设备编号：0304\n设备：3号楼4层楼道监控\n状态：偶发物品移位','0502':'设备编号：0502\n设备：5号楼2层楼道监控\n状态：运行正常','0504':'设备编号：0504\n设备：5号楼4层楼道监控\n状态：存在间歇性信号干扰','0505':'设备编号：0505\n设备：5号楼花园监控\n状态：2016年8月后存在盲区','0306':'设备编号：0306\n设备：3号楼消防通道监控\n状态：2015年8月后存在盲区'};
    document.getElementById('queryBtn').addEventListener('click',()=>{const e=document.getElementById('queryInput').value.trim(),t=document.getElementById('queryResult');t.style.display='block';t.innerText=deviceDB[e]||'未查询到该设备信息'});
    document.getElementById('tabBar').addEventListener('click',function(e){if(e.target.classList.contains('tab')){document.querySelectorAll('#tabBar .tab').forEach(e=>e.classList.remove('active'));document.querySelectorAll('#page30 .tab-content').forEach(e=>e.classList.remove('active'));e.target.classList.add('active');document.getElementById('tab-'+e.target.dataset.tab).classList.add('active')}});
    const allSearchTexts=[
        "陈默：工号0037，2015.8.10入职，住地下室。面貌与陈建国相似。处理2017-004失踪。",
        "陈建国：原物业经理，工号0001，2005入职，2015离职。2005精神失常。处理2005-001。",
        "王秀莲：保洁员，工号0007，2005.7.20意外身亡。",
        "刘长福：保安队长，工号0012，2005入职至今。处理2015-003失踪。",
        "赵文彬：保安，工号0025，2012入职至今。处理2016-003失踪。",
        "王芳：2015.8.15失踪，坐标31-45。刘长福处理。",
        "张丽：2016.8.20失踪，坐标28-51。赵文彬处理。",
        "刘敏：2017.12.25失踪，坐标32-57。陈默处理。",
        "地下室：陈默住所。2005加固45000元，2018维修20000元。",
        "乱葬岗：原址传闻，地藏菩萨石像出土。",
        "往生咒：钱奶奶每日念诵。",
        "精神鉴定：2005年7月8000元，2015年8月15000元。",
        "财务：2005-2018各年支出详见财务记录。"
    ];
    document.getElementById('searchBtn').addEventListener('click',()=>{
        const kw = document.getElementById('searchInput').value.trim().toLowerCase();
        const resultsDiv = document.getElementById('searchResults');
        resultsDiv.style.display='block';
        if(!kw) return resultsDiv.innerHTML='<div class="result-item">请输入关键词。</div>';
        const words = kw.split(/\s+/).filter(w=>w.length>0);
        let filtered = [];
        if(words.length===1){
            const w = words[0];
            filtered = allSearchTexts.filter(text=>text.toLowerCase().includes(w));
        } else {
            filtered = allSearchTexts.filter(text=>words.every(w=>text.toLowerCase().includes(w)));
        }
        if(filtered.length>0){
            resultsDiv.innerHTML = `<div class="result-item">搜索"${kw}"，找到 ${filtered.length} 条记录：</div>`;
            filtered.forEach((text,i)=>resultsDiv.innerHTML+=`<div class="result-item">[${i+1}] ${text}</div>`);
        } else {
            resultsDiv.innerHTML = '<div class="result-item">未找到相关记录。</div>';
        }
    });
    let countdownTimer=null,modalRespawnTimer=null;
    function clearModalSchedule(){if(modalRespawnTimer){clearTimeout(modalRespawnTimer);modalRespawnTimer=null}if(countdownTimer){clearInterval(countdownTimer);countdownTimer=null}const e=document.querySelector('.layer2-modal-overlay');e&&e.remove()}
    function scheduleNextModal(){if(modalRespawnTimer)clearTimeout(modalRespawnTimer);const e=30000+30000*Math.random();modalRespawnTimer=setTimeout(()=>{document.getElementById('page30').classList.contains('active')&&createCountdownModal()},e)}
    function createCountdownModal(){clearModalSchedule();const e=document.createElement('div');e.className='layer2-modal-overlay';e.innerHTML='<div class="layer2-modal"><div class="modal-title"><span>系统警告</span><span class="window-btn close-modal-x">×</span></div><div class="modal-body"><p>检测到未授权访问</p><p>系统将在 <span id="countdownDisplay">60</span> 秒后自动关闭</p></div><button class="modal-btn" id="closeModalBtn">确定（关闭弹窗）</button></div>';document.getElementById('gameContainer').appendChild(e);let t=60;const o=document.getElementById('countdownDisplay');countdownTimer=setInterval(()=>{t--;o&&(o.textContent=t);t<=0&&(clearInterval(countdownTimer),countdownTimer=null,e.remove(),forceSystemShutdown())},1000);function n(){countdownTimer&&(clearInterval(countdownTimer),countdownTimer=null);e.remove();scheduleNextModal()}document.getElementById('closeModalBtn').addEventListener('click',n);e.querySelector('.close-modal-x').addEventListener('click',n)}
    function forceSystemShutdown(){clearModalSchedule();stopAudio();document.querySelectorAll('#gameContainer .page').forEach(e=>e.classList.remove('active'));document.getElementById('gameContainer').innerHTML='';const e=document.createElement('div');e.className='ghost-text';e.textContent='你不该到这里的';document.getElementById('gameContainer').appendChild(e);e.addEventListener('animationend',()=>{e.style.color='rgba(255,255,255,0.8)';e.style.textShadow='0 0 50px rgba(255,255,255,0.8)'})}
    document.getElementById('layer3Link').addEventListener('click',()=>{document.getElementById('layer3PwdBox').style.display='block'});
    document.getElementById('layer3Btn').addEventListener('click',()=>{
        if('314528513257'===document.getElementById('layer3Pwd').value){
            showPageWithEffect(50);document.getElementById('gameContainer').className='layer3';setTimeout(()=>initTerminal(),500);
        } else {
            document.getElementById('layer3Tip').innerText='密码错误！';
        }
    });
    const terminalDB={
        '001':'王芳 | 2015年 | 3号楼消防通道',
        '002':'张丽 | 2016年 | 5号楼花园',
        '003':'刘敏 | 2017年 | 1号楼102室',
        '004':'当前管理员 | 相似度68.7%'
    };
    const terminalCommands={
        'help':()=>'命令：LIST / MOTHER / FATHER / WHOAMI / SEARCH [编号] / CLEAR',
        'list':()=>'[001]王芳 [002]张丽 [003]刘敏 [004]扫描中...',
        'mother':()=>'核心镜像：mother.ini 规则：SIMILARITY>70%→TRACK→ARCHIVE',
        'father':()=>'墙上的刻痕…按她们回来的顺序…北…东…北…东…',
        'whoami':()=>'面部相似度68.7% 与陈建国重合度89% 与陈默重合度91%',
        'clear':()=>{document.getElementById('terminalOutput').innerHTML='';return''}
    };
    function terminalSearch(kw){
        const k = kw.trim().toLowerCase();
        const matched = Object.keys(terminalDB).filter(key=>key.toLowerCase().includes(k)||k.includes(key.toLowerCase()));
        if(matched.length>0) return matched.map(key=>terminalDB[key]).join('\n\n---\n\n');
        return '无此记录';
    }
    function initTerminal(){
        const inp=document.getElementById('terminalInput'),out=document.getElementById('terminalOutput');
        if(!inp||!out)return;inp.focus();
        inp.addEventListener('keydown',function(e){
            if(e.key==='Enter'){
                const cmd=inp.value.trim();if(!cmd)return;
                const ul=document.createElement('div');ul.className='output';ul.innerHTML='<span class="prompt">></span> '+cmd;out.appendChild(ul);
                let r='';const parts=cmd.split(/\s+/),mc=parts[0].toLowerCase(),arg=parts.slice(1).join(' ');
                if(mc==='search'&&arg)r=terminalSearch(arg);
                else if(terminalCommands[mc])r=terminalCommands[mc]();
                else r='未知命令。';
                if(r){const rl=document.createElement('div');rl.className='output';rl.textContent=r;out.appendChild(rl);}
                out.parentElement.scrollTop=out.parentElement.scrollHeight;inp.value='';
            }
        });
        document.getElementById('terminal').addEventListener('click',()=>inp.focus());
    }
    document.addEventListener('keydown',function(e){if(e.key==='Escape'){clearModalSchedule();showPage(2);document.getElementById('gameContainer').className='';}});
    </script>
</body>
</html>
