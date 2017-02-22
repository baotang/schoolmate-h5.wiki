# 注册登录

1. 同学姓名

*  获取

```
[post]/index.php/Regverify/getRandomName
```
> 请求参数

```javascript
prop: {
  role: 'student',
  class: '1212121',
  department: '人力资源部'
}
```
* 校验

```
[post]/index.php/Regverify/verifyRandName
```

> 请求参数

```
prop: {
    role: 'student',
    class: '1212121',
    namestr: 'name1,name2,name3'
}
```

2. 短信验证码

* 获取
```
[post]/index.php/Regverify/getCode
```
> 请求参数

```
prop: {
    phone:'13555555555'
}
```
* 校验
```
[post]/index.php/Regverify/verify
```
> 请求参数

```
prop: {
    phone:'13555555555',
    code:'1212'
}
```
3. 注册提交

```
[post]/index.php/Profile/upProfile
```
> 请求参数

```
prop:{
    "password":"",
    "name":"张元勋",
    "gender":"男",
    "birthday":"1988/01/01",
    "bprovince":"天津",
    "bcity":"河西",
    "role":"student",
    "company":"",
    "industry":"",
    "job":"",
    "department":"",
    "detail_job":"",
    "enrol_time":"2013/04/05",
    "graduate_time":"2007/01/01",
    "major":"宝石及材料工艺学",
    "province":"",
    "city":"",
    "wechat":"daadadad",
    "phonenum":"15901126559",
    "resource_description":"",
    "class":"2167160301",
    "nameErrorCount":0,
    "passedNameCheck":true
}
```