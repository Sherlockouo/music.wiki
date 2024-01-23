# 如何参与开发？
## 1. 安装 node,pnpm 环境(如果已经完成，跳过)
```
// 也许你需要处理下 electron 镜像的位置
pnpm config set electron_mirror=https://repo.huaweicloud.com/electron/
// registry 我用的是 
registry=http://mirrors.cloud.tencent.com/npm/
```
### 1.1 安装 node
推荐使用 nvm（无 windows 版本） 进行 node 版本管理 
[nvm-github地址](https://github.com/nvm-sh/nvm)

`node >= 16.0.0` 我用的 `v18.12.1`（推荐版本)
[node下载地址](https://nodejs.org/dist/)

### 1.2 安装 pnpm 
```
// 这将为你安装 pnpm 包管理器

npm i -g pnpm 
```
## 2. 进入项目根目录
```
// 安装项目依赖

pnpm i 
``` 

## 3. 安装完成后
### 3.1 拷贝 env 文件
 将根目录 和 server目录下的`.env.example` 文件原地复制一个，并改名为 `.env`。
### 3.2 启动项目 
根目录下执行
`pnpm dev`

## 4. 如何打包

```
// 根目录执行以下命令

pnpm package

```

