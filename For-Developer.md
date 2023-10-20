# 如何参与开发？
## 1. 安装node,pnpm环境(如果已经完成，跳过)
### 1.1 安装node
推荐使用 nvm进行node版本管理 
[nvm-github地址](https://github.com/nvm-sh/nvm)

`node >= 16.0.0` 我用的 `v18.12.1`（suggested)
[node下载地址](https://nodejs.org/zh-cn)

### 1.2 安装pnpm 
```
// 这将为你安装pnpm包管理器
npm i -g pnpm 
```
## 2. 进入项目根目录
```
// 安装项目依赖
pnpm i 
``` 

## 3. 安装完成后
### 3.1 拷贝env文件
 将`.env.example` 文件到 `.env`。 根目录 和 server目录下都有一个
### 3.2 启动项目 
根目录下执行
`pnpm dev`

## 4. 如何打包
### 4.1 在项目根目录(music or 你项目名称的根目录)下执行一下命令build

```pnpm build```

### 4.2 去packages/desktop下执行一下命令进行打包
> 理论上和执行 pnpm pack是一样的但是，我这里不行(应该是pack命令冲突了,后面会更新下打包命令)，所以就单独拿出来到命令行执行

```
// 1. 方式一(todo)
pnpm package
// 2. 方式二
pnpm electron-builder build -c .electron-builder.config.js

```

