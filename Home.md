public  void loadElements(String FilePath)
		{
			 Properties prop = new Properties();
			    try {
						//File file = new File("C:\\WebAutomation\\ObjectRepository\\ROLB.txt");
						File file = new File(FilePath);
						FileInputStream objInput = null;
						objInput = new FileInputStream(file);
						prop.load(objInput);
						objInput.close();
						for (String key : prop.stringPropertyNames()) {
						String value = prop.getProperty(key);
						map.put(key, value);
			  	   }
			    	            
			    }
			    catch (Exception e) {}
		}
		
		public String getHashmapValue(String keyNameField) {
		   		String  value = map.get(keyNameField);
		   		return value;
		}
		
		//Status
		
		public  void tcpass(String tcname,WebDriver driver) throws IOException, SQLException, AutomationException {
			// TODO Auto-generated method stub
			
			PropertyConfigurator.configure(AutomationConstants.Log4jVar);
			String TIME=this.getCurrentTime();
			System.out.println("TIME !!!"+TIME);
			String[] valueToWrite={tcname,"PASS",TIME};
		
			objExlUtils.writeToExcel ( LoggingFunction.ExcelReport, "ExcelReport.xlsx", "DetailedReport", valueToWrite);
			getSnapshot(driver,tcname +"_PASS");
	       // Reporter.log("testcase " +tcname +" PASS");
	       // objLog.info("testcase " +tcname +" PASS");
	        
	        //screenshot path tcname in both
	        System.setProperty("org.uncommons.reportng.escape-output", "false");
	        
	        String absolute = LoggingFunction.ScreenShotReport+tcname+"_PASS.png";
	        
			Reporter.log("====================================================================================================");
			Reporter.log("Testcase |"+ tcname  +"|  |PASS|");
			Reporter.log("<a href=\""+absolute +"\"><img src=\"file:///" +absolute +"\" alt=\"\""+ "height='100' width='100'/> "+"<br />");
	       
	        Reporter.log("====================================================================================================");
	        objLog.info("====================================================================================================");
	        objLog.info("Testcase |"+ tcname  +"|  |PASS|");
	        objLog.info("====================================================================================================");
		}
		
		//
		public  void tcSkip(String tcname,WebDriver driver) throws IOException, SQLException, AutomationException {
			// TODO Auto-generated method stub
			
			PropertyConfigurator.configure(AutomationConstants.Log4jVar);
			
			String[] valueToWrite={tcname,"SKIP"};
		
			objExlUtils.writeToExcel ( LoggingFunction.ExcelReport, "ExcelReport.xlsx", "DetailedReport", valueToWrite);
	       
	        System.setProperty("org.uncommons.reportng.escape-output", "false");
	        
			Reporter.log("====================================================================================================");
			Reporter.log("Testcase |"+ tcname  +"|  |SKIP|");
			Reporter.log("====================================================================================================");
	        objLog.info("====================================================================================================");
	        objLog.info("Testcase |"+ tcname  +"|  |SKIP|");
	        objLog.info("====================================================================================================");
		}
		
		public  void tcFailed(String tcname,WebDriver driver,Exception e) throws IOException, SQLException, AutomationException {
			// TODO Auto-generated method stub
			
			PropertyConfigurator.configure(AutomationConstants.Log4jVar);
			String TIME=this.getCurrentTime();
			System.out.println("TIME !!!"+TIME);
			String[] valueToWrite={tcname,"FAIL",TIME};
			//String[] valueToWrite={tcname,"FAIL"};
		
			objExlUtils.writeToExcel ( LoggingFunction.ExcelReport, "ExcelReport.xlsx", "DetailedReport", valueToWrite);
			getSnapshot(driver,tcname +"_FAIL");
			String absolute = LoggingFunction.ScreenShotReport+tcname+"_FAIL.png";
	        System.setProperty("org.uncommons.reportng.escape-output", "false");
	        if(e.getMessage().length()>100) {
	        	Reporter.log(e.getMessage().substring(0, 100));
	        	objLog.info(e.getMessage().substring(0, 100));
	        	
	        }
	        else {
	        	Reporter.log(e.getMessage());
	        	objLog.info(e.getMessage());
	        }
	        if(e.getMessage().length()>200) {
	        	objLog.info(e.getMessage().substring(101, 200));
	        }
	        else if(e.getMessage().length()>300){
	        	objLog.info(e.getMessage().substring(201, 300));
	        }
			Reporter.log("====================================================================================================");
			Reporter.log("Testcase |"+ tcname  +"|  |FAIL|");
			Reporter.log("<a href=\""+absolute +"\"><img src=\"file:///" +absolute +"\" alt=\"\""+ "height='100' width='100'/> "+"<br />");
			Reporter.log("====================================================================================================");
	        objLog.info("====================================================================================================");
	        objLog.info("Testcase |"+ tcname  +"|  |FAIL|");
	        objLog.info("====================================================================================================");
	        Assert.fail(e.getMessage());
		}



