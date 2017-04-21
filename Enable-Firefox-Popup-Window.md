package CheckboxExample.CheckboxExample;

import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.firefox.FirefoxProfile;
import org.openqa.selenium.firefox.internal.ProfilesIni;

public class EnableFirefoxBrowserPopup {
	
	WebDriver driver;
	

	@Before
	public void setup(){
		ProfilesIni profile= new ProfilesIni();
		//Please see the how to create xyzProfile firefox profile here // http://www.guru99.com/firefox-profile-selenium-webdriver.html
		FirefoxProfile myProfile =profile.getProfile("TestingProfile");
		//myProfile.setPreference("security.mixed_content.block_active_content", true);
		//myProfile.setPreference("browser.popups.showPopupBlocker", false);
		
		driver=new FirefoxDriver(myProfile);
		driver.get("http://www.popuptest.com/");
	}
	
	@Test
	public void test() {
		
		driver.findElement(By.xpath("//a[@href='popuptest1.html']")).click();
		System.out.println("Madhu");
		
	}

}
