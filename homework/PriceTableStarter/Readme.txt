1. 背景與置中
    原：body { display: flex; justify-content: center; align-items: center; min-height: 100vh; }。
    Bootstrap：直接在 <body> 標籤加上 `d-flex justify-content-center align-items-center min-vh-100`。

2. 主卡片
    原：背景色、圓角、陰影、padding 。
    Bootstrap：在外層容器使用 `bg-light` (淺灰背景)、`rounded-3` (圓角)、`shadow-lg` (大陰影)、`p-4 p-md-5` (內距)。

3. 排版與RWD網格
    原：使用 display: flex 搭配 @media query 改變排版方向。
    Bootstrap：使用 `row` 包覆，並在三個區塊加上 `col-md-4`。

4. 文字與清單
    把 <ul> 的預設點點拿掉：使用 `list-unstyled`。
    使用 `text-uppercase`。
    在 row 上面加上 `text-center`。
    使用 `fs-1 fw-bold` (字體大小 1、粗體)。

5. 按鈕
    使用 `btn btn-outline-secondary rounded-pill`。
    inline style 蓋過背景色，(#38a5db)。
