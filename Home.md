# Welcome to the QA-Process wiki!

## Objective: Create a guide with the steps, procedures, templates and all considerations to define a QA Process for every company that need to implement one. 

## QA Profile
[QA Profile](https://drive.google.com/open?id=11yWOPoJCdknZzt2kZfhsPVkdD5b_CmY3U739rXpJqKY)

**Tools:**

[Selenium IDE](http://www.seleniumhq.org/projects/ide/)
[Template for Automation (Maven)](https://github.com/Ardesco/Selenium-Maven-Template)

**Phase 1. **
Make a Map of the product and define the common workflows 

Define a test plan:
(insert link here of the template one page test plan)

*************************************************************************************

Define the structure where all the files of the test record with selenium IDE will be organized
(insert here the regular structure )


**************************************************************************************
## How To Handle the most common elements with the framework

### Textbox by ID:
> driver.findElement(By.id("email")).clear();
> driver.findElement(By.id("email")).sendKeys("francisco+admin@agavelab.com");

### Button by ID:
> driver.findElement(By.xpath("//button[@type='submit']")).click();












