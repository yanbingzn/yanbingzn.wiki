一．解决方案简介：
 
1、NFine.Code 底层核心类（开发时不涉及，可编绎成dll提供）。
2、NFine.Data 数据层（开发时不涉及，可编绎成dll提供）。
3、NFine.Application  应用（有点类似业务逻辑层） 
4、NFine.Domain 领域层。
5、NFine.Mapping 数据库映射。
6、NFine.Repository 数据访问。
7、NFine.Web 前端视图及控制器。
可以根据下图对各层进一步理解：
 

框架最终界面：
 
二．框架主要运用技术：
1、前端技术
（1）JS框架：jquery-2.1.1、Bootstrap.js、JQuery UI
 
（2）CSS框架：Bootstrap v3.3.4
 

 

界面中根据需要class=“”，class="form-control“
font字体样式 
<i class="fa fa-bars"></i> 图标字体
http://www.fontawesome.com.cn/icons/bars/ 字体图标查询库
 
（3）客户端验证：jQuery Validation Plugin 1.9.0。
 
使用：NFine中使用jquery验证
 
 
（4）在线编辑器：ckeditor（没有）、simditor
   
 
 
（5）上传文件：Uploadify v3.2.1（没有）
（6）动态页签：Jerichotab，（自己改造indextab），
 
（7）数据表格：jqGrid、Bootstrap Talbe
  
JqGrid实例学习：
http://blog.mn886.net/jqGrid/   （jqGrid实例）
http://trirand.com/blog/jqgrid/jqgrid.html 
 
使用：NFine框架中使用dataGrid表格
 
 
（8）对话框：layer-v2.3（弹出层组建）
NFine中改名为dialog.js, 有关layer的方法调用在framework-ui.js中
    【弹出alert】
 【弹confirm对话框】
官网学习：
http://layer.layui.com/  （官网）
http://www.layui.com/demo/  demo例子（也包括树、日期控件、进度条、选项卡）
http://www.layui.com/doc/  （官方文档学习）
使用：NFine框架中使用Layer.
 （界面中js,添加按钮事件）
 
（framework-ui.js 脚本中调用layer.open() 调用layer的弹出窗口）
  
（弹出的就是试图Form）
（9）下拉选择框：jQuery Select2
 
官网学习：
https://select2.github.io/examples.html 
使用：NFine框架中如何用的select2
 
（Area下的Form.cshtml视图）
 
（控件绑定framework-ui.js中封装的bindSelect()）
 
（bindSelect方法通过ajax，动态调用select2()）
 
（10）树结构控件：jQuery zTree、jQuery wdtree
 
官网学习：
http://www.html580.com/9616 
http://www.treejs.cn/v3/demo.php#_101 （ztree）
使用：NFine框架中使用wdtree
 （Role的Form.cshtml视图）
 
 
（tree.js）
 
（11）页面布局：jquery.layout.js 1.4.4
 
使用：NFine框架中使用layout
 
 （ItemsData\Index.cshtml 视图）
 （layout.js）
 


（12）图表插件：echarts、highcharts
 
官网学习：
http://echarts.baidu.com/examples.html （echarts官网图表）
https://www.hcharts.cn/demo/highcharts （highcharts 官网图表）

使用：NFine框架中使用echarts
 
   （服务器监控）

使用：NFine框架中使用highcharts
 
 
 （视图）
比较：
 
（13）日期控件： My97DatePicker
 
  （界面选择日期控件）
（14）MVC View
https://zh.wikipedia.org/wiki/User:%E5%B0%8F%E6%9C%B1/%E6%B2%99%E7%9B%92/ASP.NET_MVC
http://www.jianshu.com/p/5f6156cacc76

a)	mvc 1.0-2.0版本试图以.aspx方式，如下写法
 

b)	MVC v3.0 开始，试图添加了一种更简洁的写法Razor，如下写法：
 
c)	允许部分视图—可以在多个界面共用
 
2、后端技术
（1）核心框架：ASP.NET MVC5、WEB API
 
Mvc路由
 
 
a.	// 路由名称
b.	// 带有参数的url
c.	// 参数默认值 (UrlParameter.Optional-可选的意思) );
参考：http://www.cnblogs.com/zeusro/p/RouteConfig.html

 
 
 
如何在传统的Web站点中使用路由(一般情况下用户将传统站点转化为MVC站点的项目迁移过渡)。
主要包含以下两个步骤：
      1.常见实现IRouteHandler接口的WebFormRouteHandler类，返回实现IHttpHandler接口的实例化对象(实际上任何一个Page都是一个IHttpHandler实例对象)。
public class WebFormRouteHandler : IRouteHandler
{
    public string VirtualPath { get; private set; }
    //初始化虚拟路径
    public WebFormRouteHandler(string virtualPath)
    {
        this.VirtualPath = virtualPath;
    }
    public IHttpHandler GetHttpHandler(RequestContext requestContext)
    {
        //创建实例化的页面对象
        var page = BuildManager.CreateInstanceFromVirtualPath(VirtualPath, typeof(Page)) as IHttpHandler;
        return page;
    }
}

   2. 配置全局应用程序类(Global.asax)，实现路由到传统Web Form的映射。
//映射传统的web站点
routes.Add("show", new Route("blog/show/{author}", new WebFormRouteHandler("~/pages/show.aspx")));
routes.Add("compose", new Route("blog/compose/{year}/{month}/{day}", new WebFormRouteHandler("~/pages/compose.aspx")));
然后在default.aspx中添加两个链接：
<div>
    <a href="blog/show/miracle">blog/show/miracle</a>
    <a href="blog/compose/2012/5/28">blog/compose/2012/5/28</a>
</div>

（2）安全支持：过滤器、Sql注入、请求伪造 (MVC特性类)
AuthorizeAttribute 类 多用于权限管理
我们可以重写AuthorizeAttribute达到自定义的权限管理，HandlerLoginAttribute
mvc中可以为Controller或Action添加定制特性实现登录验证【HandlerLogin】 
1.	每个action执行前都会先执行OnActionExecuting方法；（）
2.	2.FCL提供了多种方式来检测特性的存在，比如IsDefined、GetCustomAttributes方法等，IsDefined方法仅仅是判断目标有没有应用指定特性，而GetCustomAttributes方法会构造指定特性的新实例。
3.	继承AuthorizeAttribute登录特性，重写OnAuthorization方法，只需要给Controller或者Action给上标签即可。
参考：http://www.cnblogs.com/qk2014/p/4804631.html
      http://www.jianshu.com/p/5f6156cacc76

使用：NFine框架中使用第三种方式进行登录验证
 
 
在Home 首页加载的时候，判断是否已经有登录信息，
给Conrtrller添加【HandlerLogin】特性标签进行登录验证，对应的Controller下所有的action都会执行登录信息验证。
给某个特定的action添加【HandlerAjaxOnly】特性标签，对此action进行Ajax调用。 
 

一个Action可以有多个特性。
 

（3）持久层框架：EntityFramework 6.0（EF）
（4）服务端验证：实体模型验证、自己封装Validator
 
（5）缓存框架：微软自带Cache、Redis
 
（6）日志管理：Log4net、登录日志、操作日志
   
 
 
 
NFine中调用：
 
 

HandlerErrorAttribute  统一处理Error错误日志。（属于txt文本日志）
（7）工具类：
NPOI、（Word,Excle操作）可以用Apose
 
Newtonsoft.Json、（Json格式转换序列化）
 
验证码、
 
公共类库
 
