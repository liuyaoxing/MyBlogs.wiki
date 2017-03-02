注意了：Android js 接口并没有实现click()方法，所以：
`webView.loadUrl("javascript:document.getElementById(\"wap_more\").click();"); `
这种写法是不会生效的，得使用Html Dom 事件对象触发：
`webView.loadUrl("javascript:(function(){"+
	"l=document.getElementById('wap_more');"+
	"e=document.createEvent('HTMLEvents');"+
	"e.initEvent('click',true,true);"+
	"l.dispatchEvent(e);"+
"})()");`