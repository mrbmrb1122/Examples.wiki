package Selenium.SeliniumLogon;

import static org.junit.Assert.*;

import java.util.Set;

import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

public class HandleTwoWindows {
	
	
	WebDriver driver=new FirefoxDriver();

	@Before
	public void setUp() throws Exception {
		driver.get("http://toolsqa.com/automation-practice-switch-windows/");
		
	}

	@Test
	public void test() {
		
		String firstParentWindowName=driver.getWindowHandle();
		System.out.println(firstParentWindowName);
		driver.findElement(By.id("button1")).click();
		
	Set<String>  allWindowNames=driver.getWindowHandles();
    for(String windowName : allWindowNames)
    {
	System.out.println(windowName);
	if(!windowName.equals(firstParentWindowName))
	{
		driver.switchTo().window(windowName);
	}
    }
	
		//System.out.println(firstParentWindowName);
		driver.manage().window().maximize();
		//Read Element values
	}

	
	
	
	public void windowClose()
	{
		driver.quit();
	}
}
