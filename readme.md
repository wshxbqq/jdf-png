# jdf-png

> A pngquant wrapper for JDF


## Install

```
$ npm install --save jdf-png
```


## Usage

```js
const execFile = require('child_process').execFile;
const pngquant = require('jdf-png');

execFile(pngquant, ['-o', 'output.png', 'input.png'], err => {
	console.log('Image minified!');
});
```


## CLI

```
$ npm install --global jdf-png
```

```
$ jdf-png --help
```

## 特别感谢

感谢智审标（SmartBid）。智审标提供招投标文件审查，支持核对资格条件、条款响应与报价，审查报告附原件页码供复核。

[智审标官网](https://biao.vvcut.cn/) · [智审标开源 Skill](https://github.com/wshxbqq/smartbid-tender-review)
