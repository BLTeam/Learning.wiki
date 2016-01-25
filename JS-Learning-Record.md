javascript learning record
==========================

###2016-01-25
 * 1、javascript为什么叫javascript？
 * 答：就在 Netscape Navigator 2.0 即将正式发布前，Netscape 将其更名为 JavaScript，目的是为了利用 Java 这个因特网时髦词汇。
 Netscape 的赌注最终得到回报，JavaScript 从此变成了因特网的必备组件。
 [JavaScript 的历史](http://www.w3school.com.cn/js/pro_js_history.asp)
 * 2、任务
  * 1、新窗口打开时弹出确认框，是否打开
  * 2、通过输入对话框，确定打开的网址，默认为 https://github.com/BLTeam
  * 3、打开的窗口要求，宽400像素，高500像素，无菜单栏、无工具栏。
  * 参考代码：
  * ````````
  <!DOCTYPE html>
  <html>
  <head>
  <title> new document </title>    
     <script type="text/javascript">  
     function openWindon() {
        // 新窗口打开时弹出确认框，是否打开
        if (confirm("是否打开？")) {
            
            // 通过输入对话框，确定打开的网址，默认为 https://github.com/BLTeam
            var url = prompt("输入网址：","https://github.com/BLTeam");
            
            if (url) {
                //打开的窗口要求，宽400像素，高500像素，无菜单栏、无工具栏。
                window.open(url,"_black","width=400,height=500,menubar=no,toolbar=no");
            } 
            else {
                alert("地址为空！");
            }
        }
    }
    </script> 
 </head>

 <body> 
     <form>
         <input type="button" value="新窗口打开网站" onclick="openWindon()" /> 
     </form>
 </body>
 </html>
``````````