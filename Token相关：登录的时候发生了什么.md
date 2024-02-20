⚠️ 为了方便调试，如果你需要跳过token认证阶段，可以在 `interceptor/AuthInterceptor.kt`中，将 `const val DEBUG_MODE = true` 进行修改

# 发送请求
登录的时候需要三个数据：`username: string`, `timestamp: number`, `password: string`， 其中，`password`的值是密码进行 bcrypt 加密后的值

# 后端返回之后
如果成功了，后端会返回 `utoken: string`, `lifetime: number`, `timestamp: number`，接下来需要用这些生成之后**所有请求**都要使用的token。定义下面几个值
- `key`: 将后端返回的 `timestamp` 和之前发送请求的时候使用的 `timestamp` 相加，得到一个 `key: number`
- `keySpec`: 我们将 `key` 通过`toString`直接转换为16个字符的一个string，不足16B则在高位填充'X'，得到的就是 `keySpec` ，它作为之后进行AES加密的密钥
- `id`: 用户的id需要将 `utoken` 进行base64的解码，并减去后端返回的那个`timestamp`，最终得到的值就是用户的id


### [下一篇：在请求之前](https://github.com/hammer-hfut/rehearsal-room-management-backend/wiki/Token相关：在请求之前)