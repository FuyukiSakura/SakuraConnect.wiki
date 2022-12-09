## Snowfall（下雪場景）

下雪場景是一個可互動的雪景素材！

### 功能

雪景模式支援以下互動

- [開始下雪](#開始下雪)
- [停止下雪](#停止下雪)
- [更改圖案/數量/大小](#更改雪景佈置)
- [增加/減少雪量](#增加雪量)
- [變大/縮小](#變大縮小)

### 使用方法

>以下步驟需要建立一個「房間ID」，請用實際的ID代替步驟的 `<房間ID>` 部分  
>第一次存取Overlay時會自動產生一個，你也可以自行建設一個的  
>請注意：任何擁有相同ID的用家都可以存取你的房間動態！  
>註：如沒有提供ID，請用 **非OBS瀏覽器** 打開網站，否則OBS每次都會產生新的房間，互動設置會被無效化

1. 新增一個瀏覽器到直播軟件，網址

```
https://connect.sakura.live/overlays/effects/snowfall/<房間ID>
```

![image](https://user-images.githubusercontent.com/11574467/206608196-7b2e20ce-7c30-4346-a82d-501189320834.png)

2. 設置你的互動軟件

>任何有有發送HTTP請求的軟件都可以，例如：[StreamBot](https://streamer.bot/)或者[Mix It Up](https://mixitupapp.com/)

#### 開始下雪

```
https://sakuraconnect.azurewebsites.net/api/overlays/effects/snowfall/<房間ID>/start
```

#### 停止下雪

```
https://sakuraconnect.azurewebsites.net/api/overlays/effects/snowfall/<房間ID>/stop
```

#### 更改雪景佈置

|選填|參數|用途|
|----|---|----|
|*|icon|更改圖標文字（Emoji可）|
|*|snowFlakes|更改雪量|
|*|zoom|更改圖標大小|

```
https://sakuraconnect.azurewebsites.net/api/overlays/effects/snowfall/<房間ID>/update?icon=<圖標>&snowFlakes=<數量>&zoom=<大小>
```

#### 增加雪量

|選填|參數|用途|
|----|---|----|
||count|增加多少雪，負數代表減少量|

```
https://sakuraconnect.azurewebsites.net/api/overlays/effects/snowfall/<房間ID>/add?count=<數量>
```

#### 變大縮小

|選填|參數|用途|
|----|---|----|
||ratio|變大倍率，以倍數為單位（可用小數點），負數代表縮小|

```
https://sakuraconnect.azurewebsites.net/api/overlays/effects/snowfall/<房間ID>/zoom?ratio=<倍率>
```