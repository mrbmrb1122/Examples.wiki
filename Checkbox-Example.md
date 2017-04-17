package Selenium.SeliniumLogon;

import java.util.List;

import org.junit.After;
import org.junit.Before;
import org.openqa.selenium.By;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;

public class Test {
	
	WebDriver driver;
	
	@Before
	public void setup(){
		driver=new FirefoxDriver();
	}

	@org.junit.Test
	public void testApp() {

		driver.get("file:///C:/Users/Madhu/Desktop/Test.html");
		
		boolean isOpenOpenExecuted=false;
		boolean isOpenCompletedExecuted=false;
		boolean isOpencloseExecuted=false;
		int statusHeaderCoulumnPlace=0;
		int statusDetailHeaderCoulumnPlace=0;

		WebElement table = driver.findElement(By.id("table_1"));
		
		// Now get all the TR elements from the table
		List<WebElement> allHeaders = table.findElements(By.tagName("th"));
		for(int i=0;i<allHeaders.size();i++)
		{
			WebElement header=allHeaders.get(i);
			((JavascriptExecutor) driver).executeScript("arguments[0].scrollIntoView(true);", header);
			String headerText=header.getText();
			System.out.println(headerText);
			if(headerText.equals("Status"))
			{
				statusHeaderCoulumnPlace=i;
			}
			if(headerText.equals("Status Detail"))
			{
				statusDetailHeaderCoulumnPlace=i;
			}
		}
		
		//System.out.println(header);
		
		// Now get all the TR elements from the table
		List<WebElement> allRows = table.findElements(By.tagName("tr"));
		
		// And iterate rows, and getting the all cells of the row
		//for (WebElement row : allRows) {
		for(int i=0;i<allRows.size();i++)
		{
		
			WebElement row=allRows.get(i);
			//getting the all the cells of row
			List<WebElement> tds = row.findElements(By.xpath("./*"));
			
			//Now we have all the cells, now get the status, and statusDetail cells values to check
			WebElement statusElement = tds.get(statusHeaderCoulumnPlace);
			String statusString = statusElement.getText();

			WebElement statusDetailElement = tds.get(statusDetailHeaderCoulumnPlace);
			String statusDetailString = statusDetailElement.getText();
			
			//Check all 3 (open-open, open-completed, open-close )scenarios are executed or not, if all scenarios executed, just exit the test case, no need to run
			if(isOpenOpenExecuted && isOpenCompletedExecuted && isOpencloseExecuted){
				break;
			}
			
            //Check status and status Detail are open and open , and also check this scenario is executed before or not. If open-open scenario executed once, no need to run once again.
			if (statusString.equals("open") && statusDetailString.equals("open") && !isOpenOpenExecuted) {
				//First time executing this open-open scenario so, we are setting true
				isOpenOpenExecuted=true;
				//WebElement openOpenCheckBoxElement = tds.get(0);
				//openOpenCheckBoxElement.findElement(By.tagName("checkbox")).click();
				String checkboxId="checkbox_"+ (i-1);
				driver.findElement(By.id(checkboxId)).click();
				//openOpenCheckBoxElement.findElement(By.xpath(checkboxId)).click();
				// We to do some logic here
				System.out.println("Clicked");

				//openOpenCheckBoxElement.click();
				// Some other logic also to click the Submit Button
	
			}//Check status and status Detail are open and completed , and also check this scenario is executed before or not. If open-completed scenario executed once, no need to run once again.
			else if(statusString.equals("open") && statusDetailString.equals("completed") && !isOpenCompletedExecuted ){
				isOpenCompletedExecuted=true;
				String checkboxId="checkbox_"+ (i-1);
				//WebElement openCompletedCheckBoxElement = tds.get(0);
				//openCompletedCheckBoxElement.findElement(By.xpath(checkboxId)).click();
				driver.findElement(By.id(checkboxId)).click();
              // Some other logic also to click the Submit Button
				
				System.out.println("Clicked");
				
				
			}//Check status and status Detail are open and close , and also check this scenario is executed before or not. If open-close scenario executed once, no need to run once again.
			else if(statusString.equals("open") && statusDetailString.equals("close") && !isOpencloseExecuted ){
				isOpencloseExecuted=true;
				String checkboxId="checkbox_"+ (i-1);
				//WebElement openCloseCheckBoxElement = tds.get(0);
				//openCloseCheckBoxElement.findElement(By.xpath(checkboxId)).click();
				// Some other logic also to click the Submit Button
				driver.findElement(By.id(checkboxId)).click();
				
				System.out.println("Clicked");
				
			}//if status and status details scenarios other than open-open , open-completed, open-close then just skip the row.
			else{
				continue;
			}

		}

	}

	@After
	public void close(){
		driver.close();
	}
	
}