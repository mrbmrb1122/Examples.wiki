----Test Class

ublic class TableHeadersTest {
	
	WebDriver driver=new FirefoxDriver();
	

	@Before
	public void setup(){
		driver.get("https://datatables.net/");
	}
	
	@Test
	public void validateTableHeaders() {
		TableHeadersPage page= new TableHeadersPage();
		page.readPageHeadersFromUI(driver);
		ArrayList<String> constHeadersList=page.getConstHeadersList();
		ArrayList<String> headersListFromUI=page.getHeadersListFromUI();
		boolean isEquals= isTwoArrayListsWithSameValues(constHeadersList,headersListFromUI);
		assertTrue(isEquals);
	}
	
	public boolean isTwoArrayListsWithSameValues(ArrayList<String> constHeadersList, ArrayList<String> headersListFromUI)
    {
        //null checking
        if(constHeadersList==null && headersListFromUI==null)
            return true;
        if((constHeadersList == null && headersListFromUI != null) || (constHeadersList != null && headersListFromUI == null))
            return false;

        if(constHeadersList.size()!=headersListFromUI.size())
            return false;
        for(Object itemList1: constHeadersList)
        {
            if(!headersListFromUI.contains(itemList1))
                return false;
        }

        return true;
    }

}

----Page Class-----

import java.util.ArrayList;
import java.util.List;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

public class TableHeadersPage {

	ArrayList<String> constHeadersList = new ArrayList<String>();
	ArrayList<String> headersListFromUI = new ArrayList<String>();

	public void readPageHeadersFromUI(WebDriver driver) {

		WebElement table = driver.findElement(By.id("example"));
		List<WebElement> allths = table.findElements(By.tagName("th"));
		for (WebElement element : allths) {
			String headerText = element.getText();
			headersListFromUI.add(headerText);
		}

		constHeadersList.add("Name");
		constHeadersList.add("Position");
		constHeadersList.add("Office");
		constHeadersList.add("Age");
		constHeadersList.add("Start date");
		constHeadersList.add("Salary");

		setConstHeadersList(constHeadersList);
		setHeadersListFromUI(headersListFromUI);

	}

	public ArrayList<String> getConstHeadersList() {
		return constHeadersList;
	}

	public void setConstHeadersList(ArrayList<String> constHeadersList) {
		this.constHeadersList = constHeadersList;
	}

	public ArrayList<String> getHeadersListFromUI() {
		return headersListFromUI;
	}

	public void setHeadersListFromUI(ArrayList<String> headersListFromUI) {
		this.headersListFromUI = headersListFromUI;
	}

}

