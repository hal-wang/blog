---
layout: "tools"
title: "篮协腾讯云资源检查"
date: 2025-05-16 23:24:00
---

  <style>
    #startBtn, #loginBtn {
      width: 100%;
      padding: 20px 0;
      font-size: 20px;
      font-weight: bold;
      margin-top: 10px;
      margin-bottom: 10px;
    }
  </style>

  <div>
    <button id="loginBtn">登录</button>
    <button id="startBtn">开始</button>
  </div>

  <script>
    !(() => {
      document.getElementById("loginBtn").onclick = async ()=>{
          window.open("https://cloud.tencent.com/login/subAccount", "_blank");
      };
      
      document.getElementById("startBtn").onclick = async () => {
        const urls = `
          https://console.cloud.tencent.com/cdb/instance/detail?ins=8-cdb-b28cg5ri&rid=8&tab=monitor
          https://console.cloud.tencent.com/cdb/instance/detail?ins=8-cdb-ezkintla&rid=8&tab=monitor
          https://console.cloud.tencent.com/cvm/instance/detail?searchParams=rid%3D8&rid=8&id=ins-hzrik9zd&tab=monitor
          https://console.cloud.tencent.com/cvm/instance/detail?searchParams=rid%3D8&rid=8&id=ins-kajjzymd&tab=monitor
          https://www.cba.net.cn/competition/index.html#/?matchId=2786
          https://www.cba.net.cn/cbasy/index.jhtml?competitionId=54&seasonId=2275
          `
          .split("\n")
          .map((x) => x.trim())
          .filter((x) => !!x);

        for (var i = 0; i < urls.length; i++) {
          window.open(urls[i], "_blank");
          await new Promise((resolve) => setTimeout(resolve, 3000));
        }
      };
    })();
  </script>
