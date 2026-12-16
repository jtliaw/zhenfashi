<p align="center">
<img width="240" height="240" alt="icon" src="https://github.com/user-attachments/assets/39486982-c3f6-4e03-a87e-839a75aedf80" />



</p>

防毒网站没有病毒,自己可以到这一个网址看一看：https://www.virustotal.com/gui/home/upload

。

# 阵法 · 洞府堪舆

一个修仙风格的居家风水小工具（安卓）。用手机罗盘记录方向，现场拍照，由 AI「阵灵」从传统说法与实际好处两个角度，给出居家布局的参考建议。

> **这是个人兴趣作品，不是专业风水服务。**
> 想认真看风水、买房、动土、装修、择日，或做任何重要决定，**请务必另外找可信的、专业的风水师傅**；涉及结构、安全、电气的问题，请找建筑师、工程师等相关专业人士。
> 本项目**非 Anthropic、Google、Groq 的官方产品**，与它们没有任何隶属关系。

---

## 它能做什么

- **罗盘**：读取手机方向传感器，盘面带二十四山、八卦、八方位，随手机转动。手机平放（顶端朝外）或竖起（背面朝外）都可以读。
- **拍照并自动记录朝向**：按「拍照」的瞬间，会记下手机所对的方向，附在这张照片上。每个空间最多 4 张。不提供相册选图，因为没有方向的照片会让 AI 判断出错。
- **阵灵观宅**：选择空间（大门玄关、客厅、睡房、厨房、厕所冲凉房、阳台天台），AI 会指出该留空、该注意、可摆放之处。每一条都分开写：
  - **传统说法**（若受阻 / 若通畅会怎样）
  - **实际好处**（通风、采光、动线、卫生、安全）
  - 一份**免费调整清单**：开窗、挪家具、清杂物。**不推销任何「化煞」物品。**
- **读数稳定检测**：罗盘读数反复跳动时，提示附近可能有金属、电器或钢筋干扰（传统称磁场异常），请离开或校准。
- **走动测磁**：在一个空间里平举手机走一圈，统计读数跳动情况，标为「平稳 / 偶有跳动 / 干扰明显」。这只是读数稳定度的估计，不是真正测量磁场强度。
- **通用心法**：不拍照也能看的基础规则。

---

## 第一步：下载安装

1. 打开本仓库的 **Releases** 页面，下载最新的 `zhenfashi.apk`。
2. 安装时，手机会提示「允许安装未知来源应用」，允许即可。
3. 请**只从本仓库的 Releases 下载**，并可核对页面上的 SHA-256。
4. 第一次点「拍照」时，手机会问是否允许使用相机，请选允许。

> 这是调试签名的安装包，每次重新打包签名会变，所以升级时可能需要先卸载旧版再安装。

---

## 第二步：获取 API 密钥（必做）

「阵灵观宅」要用 AI 看照片，需要你**自己申请一个 API 密钥**，填进 App 里的「阵灵令牌」栏。本 App 支持下面三家，**任选一家即可**。

| 服务 | 到哪里申请 | 说明 |
|---|---|---|
| **Google Gemini** | <https://aistudio.google.com/>（Google AI Studio） | 登录 Google 账号，找到 **Get API key**，创建密钥。通常有免费额度，以官网为准。 |
| **Groq** | <https://console.groq.com/> | 注册登录后，进入 **API Keys** 创建密钥。通常有免费额度，以官网为准。 |
| **Anthropic Claude** | <https://console.anthropic.com/> | 登录后进入 **API Keys** 创建密钥。需要先设置付费，按用量计费。**与 Claude 聊天订阅是分开的。** |

### 申请到之后

1. 打开 App，在「阵灵令牌」栏的下拉选单里，选择你申请的那一家。
2. 把密钥粘贴到下面的栏位。
3. 「模型」栏有默认名称。各家的模型名称会更换，如果出现「模型不可用」之类的红字，请到该服务的官网查最新的模型名称，改在模型栏里。

| 服务 | 默认模型 | 备注 |
|---|---|---|
| Google Gemini | `gemini-flash-lite-latest` | 用不带版本号的别名，较不容易过期 |
| Groq | `meta-llama/llama-4-scout-17b-16e-instruct` | 必须选**支持看图**的模型 |
| Anthropic Claude | `claude-sonnet-4-6` | |

### 关于密钥的安全

- 密钥默认**不保存**，每次打开重新粘贴。勾选「在这部手机上记住密钥」才会保存，而且**没有加密**。
- 请在服务后台设置**每月用量或花费上限**。
- 密钥外泄或手机丢失，请立刻到服务后台删除并重新生成。
- **不要把密钥贴到 GitHub 的 Issue、截图或聊天里。**

---

## 隐私与安全

**你拍的照片会离开你的手机。** 观宅时，照片、补充说明和各照片的朝向，会直接发送到你所选的 AI 服务（Google、Groq 或 Anthropic）。本项目没有自己的服务器，也不收集任何数据。各服务如何保存和使用资料，以它们的条款为准，免费额度的条款可能更宽松，请自行查看。

App 做了这些防护：

- 每个服务第一次使用前，会弹出确认，说明资料将发送到哪里。观宅按钮上方也一直显示接收方。
- 上传前照片会重新压缩，位置、拍摄时间等隐藏信息不会带出去。
- 网络只允许连到 Google、Groq、Anthropic 三个 API 地址，其他一律拦截。
- Gemini 的密钥放在请求头里发送，不出现在网址中。
- 已关闭安卓备份，关闭了调试入口。AI 的回答只当纯文字显示。
- 「清除本机所有资料」可一键删除密钥、设置、照片和结果。
- 照片只放在内存里，关闭 App 即消失，不会写入相册。

你自己要做的：

- 拍照前避开人脸、证件、信件、门牌号码和贵重物品。
- 只从本仓库的 Releases 下载 APK。

费用由你所选的 AI 服务向你自己的账号收取。

---

## 自己打包

1. 点右上角 **Fork**，把本仓库复制到你的账号。
2. 进入 **Actions**，如果提示启用，点启用。
3. 选择 **Build APK**，点 **Run workflow**。
4. 约 5 到 10 分钟后，到你仓库的 **Releases** 下载 APK。

修改 `www/index.html` 并提交到 `main` 分支，会自动重新打包。把你自己的图标命名为 `icon.png`（1024×1024）放在仓库最外层，打包时会自动生成各种尺寸。

```
www/index.html                App 本体（单文件，无依赖）
icon.png                      App 图标原图
package.json                  Capacitor 依赖
capacitor.config.json         应用名称与 ID
.github/workflows/build.yml   自动打包 APK
```

安卓工程在打包时由 Capacitor 自动生成，不放在仓库里。

---

## 常见问题

**罗盘不跟着转？**
确认手机有方向传感器，并且离金属、电器远一点。点「开启罗盘」，如果仍然读不到，罗盘下方会出现滑杆和手指拖动备用。

**红字「模型不可用」？**
到该服务官网查最新的模型名称，改在模型栏里。

**点「拍照」没有反应？**
到手机设置里，确认已允许本 App 使用相机。

**读数不稳？**
离开金属、电器、铁门、冰箱，或把手机画 8 字校准后再试。

**桌面图标或名称没变？**
先卸载旧版再装新版，必要时重启手机。

---

## 已知限制

- 罗盘未做磁偏角校正，读数是大概值，精确判断请用实体罗盘核对。
- 不同风水流派的规则与取法并不相同，本工具只是通用参考。
- AI 的回答可能出错，也可能看不懂照片，请自行判断。
- 目前只有安卓版。

---

## 免责声明

风水对运势的影响**没有科学证据**。本工具提供的是传统文化参考，以及与通风、采光、动线、卫生有关的居家建议，**不保证任何结果**，也不能代替专业意见。这是作者的个人兴趣作品，只供娱乐与参考。**重要的事情，请找专业、可信的师傅，不要只靠这个 App。**

---

## English summary

*Zhenfa* is a personal hobby Android app: a compass plus AI feedback on room layout, written from both a traditional feng shui view and a practical view (airflow, light, safety). It is **not professional advice**. For anything important, consult a qualified feng shui master and, for structural or safety matters, a licensed professional. You must bring your own API key (Google Gemini, Groq, or Anthropic). Photos are sent directly from your phone to the service you choose; this project runs no server. Not affiliated with Anthropic, Google, or Groq. MIT licensed.

---

## 授权

MIT License，详见 `LICENSE`。
