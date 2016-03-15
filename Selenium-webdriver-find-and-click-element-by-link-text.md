Code used to click the link:
when the link is in a frame.
driver.switchTo().frame(driver.findElement(By.id("iFrm")));
driver.switchTo().frame("nav");
driver.findElement(By.linkText("Switch")).click();

WHen the html is like defined as below:
 <iframe id="iFrm" frameborder="0"></iframe>
<frame name="nav" scrolling="no" noresize="" target="main" src="topFrameCanada.aspx?now=3/15/2016 12:55:40 PM">

...
<a class="staticInActive" href="DTAdminCommon/Dealer/DlrSwitch/DealerSearch.aspx" onclick="return hilite_defaults();">Switch</a>