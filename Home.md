## 背景
TAPD中的成员列表信息和我们公司的管理是不同步的，离职人员没有及时被移除权限。

## 功能描述
- 在设置页面的 “外部API” 填入被调用的接口，并保存
- 进入TAPD “成员列表” 页面，会请求在设置页保存的API
- 根据Response中Tags，在成员列表展示标签（例如：打上 “离职” Tag）

## API规范
* POST BODY JSON

```javascript
{
  api: 'user-info',
  data: {
    users: [
      {
        nick: '',
        name: '',
        email: '',
        department: '',
        group: '',
        status: ''
      }
    ]
}

```

* Response

```javascript
{
  code: 0,
  message: 'blabla',
  data: {
    users: [
      {
        nick: '', // used as unique key
        // name: '',
        // email: '',
        // department: '',
        // group: '',
        // status: '',
        tags: [
          {
            name: '离职', // tag name
            value: 'leave',
            style: {  // tag css style
              fontSize: '10px',
              color: 'white',
              backgroundColor: 'green'
            },
            rowStyle: { // change row css style
              backgroundColor: "rgba(0, 255, 0, 0.2)"
            }
          }
          // ... other tags
        ]
      }
    ]
  }
}
```

## Test
test external API：https://platform-179306.appspot.com/tapd-assist-external-api-test

在TAPD助手中测试会提交贵公司数据，我们承诺不会搜集记录这些数据。





