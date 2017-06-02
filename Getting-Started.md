# 开始 & 安装
### Node（CommonJS）
```
#安装
npm install bezier-animation
```
```
// 使用bezier
var bezier = require('bezier-animation')
//初始化bezier对象
var animation=new bezierAnimation(1,
    'linear',
    function(p1,p2){console.log("p1,p2",p1,p2)}
);
//播放动画
animation.play();
```
### RequireJS（AMD）
```
// 配置 bezier 路径
require.config({
    paths: {
        bezier: 'https://lucefer.github.io/bezier/dist/bezier-animation'
    }
})
// 加载 bezier
require(['bezier'], function(bezier){
    // 使用 bezier
    var animation = new bezier(
        1,
        "linear",
        function(p1,p2){
            console.log("p1,p2",p1,p2)
        }
    )
    animation.play()
})
```
