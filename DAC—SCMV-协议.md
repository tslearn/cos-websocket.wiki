## 目的
该协议定义客户端和服务器端通信的数据格式

## 数据类型定义
##### string 字符串
##### number 数值
##### 


## DAC 客户端到服务器端的数据格式
##### 数据类型 
Json
##### 数据格式
```javascript
{
  D: string,
  A: Array<number|string|boolean|Date|Array<number|string|boolean|Date>|HashMap>,
  C: number,
}
```
## SCMV 服务器端到客户端的数据格式
#### 数据类型 
Json
#### 数据格式
```javascript
{
  S: boolean,
  C: number,
  M: string,
  V: number|string|boolean|Date|Array<number|string|boolean|Date>|Object
}
```





