# 第2次隨堂題目-隨堂-QZ2
>
>學號：112111118 
><br />
>姓名：李堂誌
>


1. a.

Ans: 
```js
陣列儲存，const不可變動
```

1. b.

Ans:
```js
function getLowStock(products) {
  var newProducts = []; //宣告陣列用來存放庫存量少於10的商品
    
    for (var i = 0; i < products.length; i++) { //用for迴圈查看所有商品
        if (products[i].stock < 10) { //資料商品數量少於10,則執行下列程式

            newProducts.push(products[i].name); //將商品庫存少於10的商品使用push()新增至陣列newProducts中
        }
    }
    console.log("庫存少於 10 的項目：",newProducts); // 印出"少於 10 的項目："以及newProducts陣列內容
    return newProducts; //回傳newProducts陣列
}
```

1. c.

Ans:
``` js
function updateStock(products, updates) {
  const updatedProducts = []; //需告一個新的陣列用於存放更新資料

  for (let i = 0; i < products.length; i++) { //使用for迴圈查看所有商品
    const product = products[i]; //將目前商品存放在product變數中
    const productName = product.name; //將目前商品名稱存放在productName變數中
    let newStockValue; //宣告一個變數用於存放更新後的庫存量
    
    // 檢查是否有需要更新的庫存量
    if (updates.hasOwnProperty(productName)) { 
      newStockValue = updates[productName]; //若有則將更新後的庫存量存放在newStockValue變數中
    } else { 
      newStockValue = product.stock; //若無則將原本的庫存量存放在newStockValue變數中
    }
    
    const newProduct = { //建立一個新的物件用於存放更新後的商品資料
      name: productName, //商品名稱不變
      stock: newStockValue //庫存量使用更新後的值
    };
    
    updatedProducts.push(newProduct); //將新的商品物件新增至updatedProducts陣列中
  }

  console.log("--- 庫存更新結果 ---"); //印出字串"--- 庫存更新結果 ---"
  for (let i = 0; i < updatedProducts.length; i++) { //使用for迴圈查看所有更新後的商品
    const product = updatedProducts[i]; //將目前商品存放在product變數中
    console.log(`${product.name} 的庫存： ${product.stock}`); //印出商品名稱以及更新後的庫存量
  }
  console.log("----------------------");
  
  return updatedProducts; //回傳更新後的商品陣列
}
```

2. a.

Ans:
```js
  switch (url) { //根據網址列不同的請求路徑，使用switch判斷設定不同的回應內容
    case '/': //當請求為「/」
      answer = 'index.html 輸出部分'; //設定回應內容為字串'index.html 輸出部分'
      break; //結束本次case

    case '/calculator': //當請求為「/calculator」
      answer = 'index2.html 輸出部分'; //設定回應內容為字串'index2.html 輸出部分'
      break; //結束本次case

    default: //如果請求皆非,則執行default
      answer = 'error.html 輸出部分'; //設定回應內容為字串'error.html 輸出部分'
      break; //結束本次case
    }
```
  答案1. ![alt text](image-1.png)

  答案2.![alt text](image-2.png)

  答案3.![alt text](image-3.png)


2. b.

Ans:
``` js
  switch (req.url) { //根據網址列不同的請求路徑，使用switch判斷設定不同的回應內容
    case '/': //當請求為「/」
      filePath = '/index.ejs'; //設定回應內容為讀取檔案'/index.ejs'
      break; //結束本次case
    case '/calculator': //當請求為「/calculator」
      filePath = '/index2.ejs'; //設定回應內容為讀取檔案'/index2.ejs'
      break; //結束本次case
    }

  // 判斷是否為靜態資源請求（CSS、JS、PNG）,如果其中之一符合,則執行下列程式
  if (req.url.endsWith('.css') || req.url.endsWith('.js') || req.url.endsWith('.png')) { 
    fileOtherFile = req.url; //設定回應內容為請求的路徑
    }
```
答案1跟答案2. ![alt text](image-4.png)

2. c.

Ans:
```js
  const error404File = './index3.ejs'; //宣告一個變數將404 錯誤頁面的 EJS 模板路徑指定給他

        fs.readFile(error404File, 'utf8', (err404, content404) => { //讀取404 錯誤頁面的 EJS 模板文件,編碼為utf8(避免中文亂碼),
        //  err404為錯誤物件,content404為讀取到的文件內容
          
          res.writeHead(404, { 'Content-Type': 'text/html; charset=utf-8' }); //設定 HTTP 狀態碼 404（找不到資源）
          if (err404) { //檢查404 錯誤頁面的 EJS 模板文件是否讀取失敗
            console.error('讀取失敗:', err404); //輸出錯誤訊息
            res.end('404 Not Found'); //向客戶端發送404錯誤訊息
          } else { //404 錯誤頁面的 EJS 模板文件讀取成功

            res.end(content404); //將404 錯誤頁面的內容發送給客戶端
          } 
        });
```
答案1. ![alt text](image-5.png)

2. d.

Ans:
```js
三次
```















