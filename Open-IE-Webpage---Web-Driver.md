I am working on upgrade selenium framework code on a new Application which mainly using IE. 
COde is updated as following:
		File file = new File('filepath');
		System.out.print(file.getAbsolutePath());
        System.setProperty("webdriver.ie.driver",file.getAbsolutePath());
        
        DesiredCapabilities capab = DesiredCapabilities.internetExplorer();
        capab.setCapability(
            InternetExplorerDriver.INTRODUCE_FLAKINESS_BY_IGNORING_SECURITY_DOMAINS,
            true);
        capab.setCapability(InternetExplorerDriver.INITIAL_BROWSER_URL, "www.google.com");

        //capab.internetExplorer().setCapability("ignoreProtectedModeSettings", true);
        capab.setBrowserName("iexplore"); 
        capab.setPlatform(Platform.WINDOWS);        
        capab.setCapability("IE.binary", SystemConstants.IEEXE);
        capab.setCapability(CapabilityType.ACCEPT_SSL_CERTS, true);
        capab.setJavascriptEnabled(true);
        capab.setCapability("requireWindowFocus", true);
        capab.setCapability("enablePersistentHover", false);
        WebDriver driver = new InternetExplorerDriver(capab);
