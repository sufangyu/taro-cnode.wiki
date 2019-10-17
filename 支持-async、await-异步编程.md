### 安装包依赖包
```bash
npm install --save @tarojs/async-await
```

### 在项目入口文件 `app.js` 中直接 import
```js
// src/app.js
import '@tarojs/async-await';
```

**注意:**
* 需要设置关闭 ES6 转 ES5 功能，开启可能报错
* 需要设置关闭上传代码时样式自动补全，开启可能报错
* 需要设置关闭代码压缩上传，开启可能报错