
## How To Handle the most common elements with the framework

### Textbox:
> driver.findElement(By.id("email")).clear();
> driver.findElement(By.id("email")).sendKeys("francisco+admin@agavelab.com");

### Button:
> driver.findElement(By.xpath("//button[@type='submit']")).click();

###Scrollbar:

###Checkbox

###Radio button

###Fill data in a table

###Pause

###Waits

###PopUp (all the interactions possible)

###Mouse over

###Right click (interaction)

###Drag and drop


###Double click 

###Delete cache

###Open something in other tab

###Verify (pending to define the list validations)



*********

package digitory;


`import org.openqa.selenium.Alert;`
`import org.openqa.selenium.By;`
`import org.openqa.selenium.NoAlertPresentException;`
`import org.openqa.selenium.WebDriver;`
`import org.openqa.selenium.chrome.ChromeDriver;`
`import org.openqa.selenium.firefox.FirefoxDriver;`
`import org.testng.annotations.AfterClass;`
`import org.testng.annotations.BeforeClass;`
`import org.testng.annotations.Test;`
`import util.PropertyLoader;`

`import java.util.NoSuchElementException;`
`import java.util.concurrent.TimeUnit;`

`import static org.testng.Assert.fail;`


`public class DigitoryBasicTest {`

    `private WebDriver driver;`
    `private String baseUrl;`
    `private boolean acceptNextAlert = true;`
    `private String user;`
    `private String password;`
    `private StringBuffer verificationErrors = new StringBuffer();`

    `@BeforeClass(alwaysRun = true)`
    `public void setUp() throws Exception {`
        `PropertyLoader.loadProperties();`
        `driver = new ChromeDriver();`
        `System.out.println("driver object = " + driver.toString());`
        `baseUrl = System.getProperty("site.url");`
        `System.out.println("base url = " + baseUrl);`
        `user = System.getProperty("user.admin.username");`
        `password = System.getProperty("user.admin.password");`
        `driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);`
    `}`

    `@Test`
    `public void testRoleAdminAdmin() throws Exception {`
        `driver.get(baseUrl + "/login");`
        `driver.findElement(By.id("email")).clear();`
        `driver.findElement(By.id("email")).sendKeys("francisco+admin@agavelab.com");`
        `driver.findElement(By.id("password")).clear();`
        `driver.findElement(By.id("password")).sendKeys("Punk8805");`
        `driver.findElement(By.xpath("//button[@type='submit']")).click();`
    `}`

    `@AfterClass(alwaysRun = true)`
    `public void tearDown() throws Exception {`
        `driver.quit();`
        `String verificationErrorString = verificationErrors.toString();`
        `if (!"".equals(verificationErrorString)) {`
            `fail(verificationErrorString);`
        `}`
    `}`
    `private boolean isElementPresent(By by) {`
        `try {`
            `driver.findElement(by);`
            `return true;`
        `} catch (NoSuchElementException e) {`
            `return false;`
        `}`
    `}`

    `private boolean isAlertPresent() {`
        `try {`
            `driver.switchTo().alert();`
            `return true;`
        `} catch (NoAlertPresentException e) {`
            `return false;`
        `}`
    `}`

    `private String closeAlertAndGetItsText() {`
        `try {`
            `Alert alert = driver.switchTo().alert();`
            `String alertText = alert.getText();`
            `if (acceptNextAlert) {`
                `alert.accept();`
            `} else {`
                `alert.dismiss();`
            `}`
            `return alertText;`
        `} finally {`
            `acceptNextAlert = true;`
        `}`
    `}`


`}`