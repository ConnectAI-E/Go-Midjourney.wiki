## 获取discord配置参数

### 1. 获取用户Token
进入[频道](https://discord.com/channels/@me)，打开network，刷新页面，找到 `messages` 的请求，这里的 authorization 即用户Token，后续设置到 `DISCORD_USER_TOKEN`

![User Token](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/915deeff-2a92-4221-9162-9bb478e54268)


### 2. 获取服务器ID、频道ID

频道的url里取出 服务器ID、频道ID，后续设置到配置项
![image](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/f392b0fe-f744-4232-9fa4-5606b4a128b4)


### 获取机器人BOT信息

打开discord[机器人开发者平台](https://discord.com/developers/applications)，创建机器人

![image](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/1c1cdc96-1af9-45c1-b1bc-4c5c2e90ce03)


生成一个Token，后续设置到`DISCORD_BOT_TOKEN`

![image](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/f827cd0f-5489-48ce-ac85-e8b7ea80671a)

![image](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/2a2834f3-ebcf-4d65-90f2-b93a0dbe3c95)

打开机器人的权限设置‼️
![image](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/a5220288-2996-46d0-87a6-373afaaf5df6)

生成一个机器人邀请链接，把生成的链接复制到浏览器，就可以邀请机器人加入步骤2中的服务器

![image](https://github.com/ConnectAI-E/go-midjourney/assets/50035229/d7a36fb0-4c71-4e2f-bc26-c4f978a0f876)

