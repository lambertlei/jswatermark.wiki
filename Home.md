Welcome to the jswatermark wiki!
轻量简单js 图文水印！<br/>

使用说明：<br/>
**一，引用jquery** ，如  `<script src="http://libs.baidu.com/jquery/2.1.4/jquery.min.js">`</script><br/>
**二，引入watermark.mini.js**，如`<script src="js/watermark.mini.js"></script>`<br/>
**三，使用**（例图中图片来源网络）<br/>
`<div >`<br/>
    `<canvas id="myCanvas" style="border-radius: 1px;"/>`<br/>
`</div>`<br/>
`<script>`<br/>
    `var imageUrl="https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1598763561378&di=d3f55c08fd945a65b4b33b803abff4c5&imgtype=0&src=http%3A%2F%2Fp0.ifengimg.com%2Fpmop%2F2017%2F1009%2FEFB94B7174A75661AE3FB564D6D76AA33FD64298_size1694_w600_h5646.jpeg";`<br/>
    `var imageWater="https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1598812031483&di=e97db2095c48787a72a0a0223d385bb0&imgtype=0&src=http%3A%2F%2Fa1.att.hudong.com%2F66%2F36%2F14300000953850128253365526441.jpg";`<br/>
    `//加载图文文字水印`<br/>
    `$.takeWatermark(
            "#myCanvas" 
            ,imageUrl 
            ,$.ImageSize.FillScreen 
            ,$.imageMarkOptions(imageWater,null,null,$.MarkPoint.Center,$.MarkDirect.Horizontal,null,1.2)
            ,$.textMarKOptions("fplei008",$.MarkPoint.Fill,$.MarkDirect.Left_Rote,"rgba(255,255,255,0.7)",1) 
    );`<br/>
`</script>`<br/>

**四，相关参数说明**<br/>
0，takeWatermark(canvasId,imageUrl,imageSizeMode,imageMarkOptions,textMarKOptions)<br/>
canvasId：画布编号；imageUrl：图片地址；imageSizeMode：图片显示尺寸；imageMarkOptions：图片水印样式（可空）；textMarKOptions：文字水印样式（可空）

1，水印位置参数 MarkPoint<br/>
   * Left_Top:0,//左上角
*    Right_Top:1,//右上角
*    Left_Bottom:2,//左下角
*    Right_Bottom:3,//右下脚
*    Center:4,//居中
*    Fill:5//满屏-文字水印模式下生效

2，水印方向参数 MarkDirect <br/>
   * Horizontal:0,//水平
*    Left_Rote:1,//左倾斜
*    Right_Rote:2//右倾斜

3，图片尺寸参数 ImageSize <br/>
   * AutoImage:0,//根据图片大小显示
*    AutoCanvas:1,//根据画布设置大小
*    AutoParent:2,//根据父级元素大小
*    FillScreen:3,//宽充满屏幕
*    AutoSmartRate:4//自动根据图片与屏幕宽高比率设置


   