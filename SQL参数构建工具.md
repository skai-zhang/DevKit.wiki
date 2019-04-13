![](https://img.shields.io/badge/class-BuildSqlParameter-green.svg) 
![](https://img.shields.io/badge/update-2019--04--13-red.svg) 
![](https://img.shields.io/badge/log-false-blue.svg)

[点我直接查看使用Demo](#使用)

## 方法

方法名称 | 用途 | 静态 | 参数 | 返回
--- | --- | :-: | --- | :-:
AndConnect | 生成And连接符集合 | T | | List<String>
OrConnect | 生成Or连接符集合 | T | | List<String>
Build | 构建SQL参数 | T | Parameters(参数集合), Connect(连接符集合) | String

## 使用

``` java
Map<String, String> Parameters = new HashMap<>();
Parameters.put("Id","1");
Parameters.put("Name","测试");
System.out.println("测试SQL构建: "+BuildSqlParameter.Build(Parameters,BuildSqlParameter.AndConnect()));
```