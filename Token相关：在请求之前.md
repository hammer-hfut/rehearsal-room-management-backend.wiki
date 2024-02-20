推荐先阅读： [登录的时候发生了什么](https://github.com/hammer-hfut/rehearsal-room-management-backend/wiki/Token%E7%9B%B8%E5%85%B3%EF%BC%9A%E7%99%BB%E5%BD%95%E7%9A%84%E6%97%B6%E5%80%99%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88)
# 概述
本次的加密逻辑为：前端发送 `token` ，后端解码出一个url，如果这个url和当前请求的url相匹配，那么认证通过
那么如何生成这个 `token` 呢

# TOKEN生成
- `urlToken`: 直接对请求的url进行AES加密就行了，密钥为之前登录的时候获取到的 `keySpec`。
```
// 加密的时候使用的url不需要携带ip和port部分
http://127.0.0.1:16458/auth/test-token ❌
/auth/test-token 🆗

// 如果是/user/{id}这种url参数，也需要带上参数
/user/114514 🆗
```
- `token` : token的拼接方式为 `Bearer [utoken][urlToken]`。比如
```
utoken = "AAABjaK8Kqg="
urlToken = "4ttjB9VHLMVstBZtEZa2N2P87U0utVJlSDdiPn6zCwQ="
token = "Bearer AAABjaK8Kqg=4ttjB9VHLMVstBZtEZa2N2P87U0utVJlSDdiPn6zCwQ="
```
之后需要将`token`赋值给`Header`的 `Authorization` 

### [下一篇: 刷新key] (https://github.com/hammer-hfut/rehearsal-room-management-backend/wiki/Token相关：刷新key)