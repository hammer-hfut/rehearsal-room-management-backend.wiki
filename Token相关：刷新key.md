推荐先阅读：[在请求之前](https://github.com/hammer-hfut/rehearsal-room-management-backend/wiki/Token%E7%9B%B8%E5%85%B3%EF%BC%9A%E5%9C%A8%E8%AF%B7%E6%B1%82%E4%B9%8B%E5%89%8D)

# 概述
以url为加密的主体，让 `token` 具有了一些动态性，但是倘若`keySpec`不变，同样的url生成的 `urlToken` 就不会变，所以我们需要进行 `key` 的刷新

# 怎么做
在login的时候，后端另外还返回了一个 `lifetime`，这就代表了我们的 `key` 的保质期，它表示key的**有效时长**（并非到期时间）

下面是本人推荐的做法：

在`key`被更改的时候（登录、刷新key），重新计算一次`key`的过期时间，在每一次打开页面的时候进行判定，如果`key`已经过期了，那么进行一次刷新key的请求

# refreshKey请求
这个请求只需要一个 `key` 作为url路径参数(进行这个请求仍然是需要携带 `token` 的)，它会返回一个 `rand: number`, `lifetime: number`
- `lifetime`: 和登录相同，代表当前 `key` 的**有效时长**
- `rand`: 运算 `key % rand`，如果结果是奇数，则 `key = key + rand` ，否则 `key = key - rand`
- 之后记得重新运算一下 `keySpec`

# 刷新时间的边界
你会发现，如果一直不请求，`key` 似乎就不会刷新了！事实上，后端并不会记录 `key` 的有效时间，也就是说，除非你主动请求刷新， 否则当前的`key` 本身是永远有效的

这样做是为了解决极限刷新时间的问题，譬如在连续多个请求中，key中途失效了，等一系列问题

这样带来的好处就是更加简单的 `key` 刷新逻辑，不用担心 `key` 中途过期带来的麻烦，也让 `key` 刷新的时机更加宽泛（完全没必要使用定时器了），而且虽然`key`本身会不过期，但是`utoken`是强时效性的，所以不必担心
