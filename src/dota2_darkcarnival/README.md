# 📚 DOTA2 暗黑狂欢商店 Dark Carnival Store 代币筛选英雄

> DOTA2 `Dark Carnival` **_Dark Carnival_** <Dark Carnival>

## 🛠️ 描述

-   进入 `浏览器插件市场` 安装 `油猴/Tampermonkey` 插件
-   点击油猴插件 ~ 获取新脚本 点击 [GreasyFork](https://greasyfork.org/zh-CN)
-   搜索 【`DOTA2 暗黑狂欢商店 Dark Carnival Store`】~ 安装脚本
-   安装成功后 手动打开 完美 `DOTA2` 维基官网页面(https://wiki.dota2.com.cn/)
-   首次打开网页 等待 10 秒 网络加载保存在 github 的 票券图片资源
    ![](https://raw.githubusercontent.com/Zirpon/douyu-helper/main/src/dota2_darkcarnival/assets/img/all_token.png)
-   选择代币
    ![](https://raw.githubusercontent.com/Zirpon/douyu-helper/main/src/dota2_darkcarnival/assets/img/fool_token.png)
    ![](https://raw.githubusercontent.com/Zirpon/douyu-helper/main/src/dota2_darkcarnival/assets/img/fool_wheel_token.png)
    ![](https://raw.githubusercontent.com/Zirpon/douyu-helper/main/src/dota2_darkcarnival/assets/img/lovers_token.png)

-   注意并不是任意代币组合都会指示出英雄 具体参考英雄 所属 代币组合

## 🃏 第二幕（Dark Carnival Act 2）

-   数据：`darkcarnival_act2_token.json` / `darkcarnival_act2_token.js`（11 张塔罗牌标签，按 3/2/1 代币档位分组）
-   代币图片与名称：`darkcarnival_act2_token_url.js`、`assets/img/act2_*.png`
-   英雄身上的代币标记：`dota2_heros_with_traits.js` 中的 `darkcarnival2` 字段
-   `main.js`：代币列表上方显示幕切换图标（第一幕「午夜逃亡」月亮、第二幕「混乱寰宇」眼球），默认展示第二幕；切换幕时代币列表、英雄身上的代币标记和筛选结果同步切换；筛选项只取当前幕数据
-   幕切换图标：`assets/img/act1_icon.png`、`assets/img/act2_icon.png`

## 🐞 todolist

> 💥 1.3.4

-   [x] 图片全部加载完毕再执行逻辑

    > 💥 1.3.3

-   [x] 页面增加代币按钮

> 💥 1.2.3

-   [x] 预加载图片

> 💥 1.2.2

-   [x] 图片叠加 3 个 token 叠在英雄图片上

> 💥 1.2.0

-   [x] 复选框图片显示
