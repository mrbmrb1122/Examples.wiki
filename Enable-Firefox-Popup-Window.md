import org.junit.Before;
import org.junit.Test;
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
		FirefoxProfile myProfile =profile.getProfile("xyzProfile");
		myProfile.setPreference("security.mixed_content.block_active_content", true);
		driver=new FirefoxDriver(myProfile);
		driver.get("https://www.naukri.com/");
	}
	
	@Test
	public void test() {
		
		
		System.out.println("Madhu");
		
	}

}
