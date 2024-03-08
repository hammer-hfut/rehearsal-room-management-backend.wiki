⚠️为了方便调试，如果你需要跳过role的认证阶段，可以在 `application.yml` 中，将 `app-config.ignore-role = true` 进行修改
## `@RolesRequired()`

这个注解让你能够简单地控制**哪些角色能够访问这个api**这个问题

它接受最多两个参数

参数名 | 类型 | 默认值 | 描述
-- | -- | -- | --
roles | List\<String\> | - | Role的name的数组，若用户拥有这些role中的任何一个，就可以访问该接口；必填参数。
requireBand | Boolean | false | 如果设置为true，那么权限的命名空间必须是对应的band才能访问；可选参数。

`@RolesRequired(["hrm", "appointment"])`, 用户只要拥有 hrm 或 appoint 中的任何一个就可以访问该接口

**e.g.:** 
```
    @GET
    @Path("/token")
    @RunOnVirtualThread
    @RolesRequired(roles = [BasicRoles.APPOINTMENT, BasicRoles.EQUIPMENT])
    fun testToken(
        @Context headers: HttpHeaders,
    ): String {}
````



⚠️目前来说，如果需要使用 [requireBand] ，务必通过json object携带bandId, 并将bandId放在根上

```
// GOOD
"data": {
  "bandId": 123
}

// BAD
"data": 123
```

## BasicRoles
每次都手动写role的name，不方便而且很容易写错，于是我提供了`BasicRoles`！

于是就可以变成这样：`@RolesRequired([BasicRoles.HRM, BasicRoles.APPOINTMENT])`

虽然代码反而变长了，但是毕竟你有智能代码提示

⚠️在`@RolesRequired`中，鉴定Role的时候不会区分大小写，也就是说`"Reimu"`, `"reimu"`, `"REIMU"`, `"rEImU"`在判定的时候看起来是一样的！如果你有多单词命名的需要，请使用蛇形命名法，如`"hakurei_reimu"`