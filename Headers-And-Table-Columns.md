Page:


package Selenium.SeliniumLogon;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

public class OrderPage {
	
	
	
	
	public String orderTableID= "example";

	
	
	public List<String> orderTableDetails(WebDriver driver)
	{
		List<String>  haderListTexts=new ArrayList<String>();
		WebElement orderTableElement=driver.findElement(By.id(orderTableID));
		List<WebElement> orderHeadersElements=orderTableElement.findElements(By.tagName("th"));
		for(int i=0;i<orderHeadersElements.size();i++)
		{
		  WebElement header=orderHeadersElements.get(i);
		  String headerText=header.getText();
		  haderListTexts.add(headerText);
		  System.out.println(headerText);
		  
		}
		return haderListTexts;
		
		
		
	}
	
	
	public Map<String,List<String>> orderTableDetailsMap(WebDriver driver)
	{
		Map<String,List<String>> tableDetails=new TreeMap<String, List<String>>();
		
		//instalization for haderListTexts
		List<String>  haderListTexts=new ArrayList<String>();
		
		
		WebElement orderTableElement=driver.findElement(By.id(orderTableID));
		List<WebElement> orderHeadersElements=orderTableElement.findElements(By.tagName("th"));
		for(int i=0;i<orderHeadersElements.size();i++)
		{
		  WebElement header=orderHeadersElements.get(i);
		  String headerText=header.getText();
		  //adding all headers one by one.
		  haderListTexts.add(headerText);
		  System.out.println(headerText);
		  
		}
		
		List<String> positionValues=new ArrayList<String>();
		//getting the table tr values
		List<WebElement> orderTableRows=orderTableElement.findElements(By.tagName("tr"));
		for(int i=1;i<orderTableRows.size();i++)
		{
			WebElement row=orderTableRows.get(i);
			//getting the td values
			List<WebElement> tds= row.findElements(By.tagName("td"));
			for(int j=0;j<tds.size();j++)
			{
				WebElement td=tds.get(j);
				String tdsText=td.getText();
				//getting the coulumn 1
				if(j==1){
					positionValues.add(tdsText);
				}
				
				System.out.println(tdsText);
			}
			/*WebElement tds=td.get(i);
			String tdsText=tds.getText();
			System.out.println(tdsText);*/
		}
		 
		
		
		//Putting values headers and positions in MAP.
		tableDetails.put("headers", haderListTexts);
		tableDetails.put("positions", positionValues);
		
		
		
		
		return tableDetails;
		
		
		
	}

}

Test Class:
package Selenium.SeliniumLogon;

import java.util.List;
import java.util.Map;
import java.util.TreeMap;

import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

import junit.framework.Assert;

public class Orders {
	
	WebDriver driver;

	@Before
	public void setUp() throws Exception {
		driver=new FirefoxDriver();
		driver.get("https://datatables.net/");
		
		
	}

	
	@Test
	public void test() {
		
		OrderPage order=new OrderPage();
		//Validating header values with Constants.
		List<String> headerTextList=order.orderTableDetails(driver);
		Assert.assertEquals(Constants.NAME, headerTextList.get(0));
		Assert.assertEquals(Constants.POSITION, headerTextList.get(1));
		Assert.assertEquals(Constants.OFFICE, headerTextList.get(2));
		Assert.assertEquals(Constants.AGE, headerTextList.get(3));
		Assert.assertEquals(Constants.START_DATE, headerTextList.get(4));
		Assert.assertEquals(Constants.SALARY, headerTextList.get(5));
		
	}
	
	@Test
	public void tableHeadersAndPositionsTest(){
		//Getting with Map 
		Map<String,List<String>> tableDetails=new TreeMap<String, List<String>>();
		
		OrderPage order=new OrderPage();
		//Retuning Map which is having Headers and Positions.
		tableDetails=order.orderTableDetailsMap(driver);
		
		List<String> headersValues= tableDetails.get("headers");
		Assert.assertEquals(Constants.NAME, headersValues.get(0));
		Assert.assertEquals(Constants.POSITION, headersValues.get(1));
		Assert.assertEquals(Constants.OFFICE, headersValues.get(2));
		Assert.assertEquals(Constants.AGE, headersValues.get(3));
		Assert.assertEquals(Constants.START_DATE, headersValues.get(4));
		Assert.assertEquals(Constants.SALARY, headersValues.get(5));
		
		
		List<String> positionsValues= tableDetails.get("positions");
		for (int i=0;i<2;i++){
			String positionValue=positionsValues.get(i);
			if(positionValue.equals("Accountant")  || positionValue.equals("Chief Executive Officer (CEO)")||positionValue.equals("	Junior Technical Author")){
				Assert.assertTrue(true);
			}else{
				Assert.assertTrue(false);
			}
		}
		
		
		
		System.out.println("Madhu");
		
	}

}

