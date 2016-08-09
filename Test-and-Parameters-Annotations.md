# Test and Parameters Annotations
Jsystem provides an extended **“TestProperties”** annotation called the **“ParameterProperties”** annotation. This annotation replaces the old **“javadoc”** annotations used until the release of JSystem 5.1, such as **“params.include”**, **“params.exclude”** and section.

## Annotations Usage

An annotation should be written just above the method it relates to, if there is also a **“javadoc”** for the method it should be between them. For example,

~~~~JAVA
/**
* Test the parameters feature
*
*/
@TestProperties(name = "check that one parameter is visible")
   public void testOneParamAndGibrish(){
        report.report("report something");
   }
~~~~~

**Note:** all annotation fields can be written in any order, comma separated.
 
*Code Example*

~~~~JAVA
@TestProperties(name = "check that one parameter is visible", paramsInclude={"intValue"})
public void testOneParamAndGibrish(){
     report.report("report something");
}
~~~~~

## @TestProperties Annotation
*TestProperties* annotation is added before a test method and supports the following fields.
* **name** – a meaningful test name, displayed on the Scenario tree and in the html logs. String.
group - used for filtering tests in the JRunner and String array.
* **returnParam** – used to define return parameters used by the flow control and String array.
* **paramsInclude** – defines which test parameters are visible in the JRunner GUI for the test method. (An empty string means “reveal no parameters“). String array.
* **paramsExclude** - defines which test parameters are not visible in the JRunner GUI for the test method. (An empty string means “reveal all parameters“). String array. 

**Note:** “paramsInclude” has priority and overrides “paramsExclude”. 

**Note:** The correct syntax for an empty parameters list is “paramsInclude={“”}” and not “paramsInclude={}”. The same is true for “paramsExclude”.
 
*@TestProperties Annotation Code Example*

~~~~~JAVA
/**
* Test the parameters feature
*/
@TestProperties(paramsInclude = {"intParam","stringParam"})
public void testEmptyInclude(){
     report.report("intParam = "+intParam);
}
~~~~~

## @ParameterProperties Annotation
The **“ParameterProperties”** annotation is added before a parameter setter and supports the following fields:
* **section** – defines the tab that the parameter belongs in the JRunner parameters – panel.
* **description** – a short description for the parameter, appears in the parameters – panel

*@ParameterProperties Annotation Code Example*

Parameter properties code example in JSystem version 5.1 and up.

~~~~~JAVA
@ParameterProperties(section="MySection",
description=" the user name for the DB")
public void setStringParam(String stringParam) {
      this.stringParam = stringParam;
}
~~~~~
 
## Test Annotations
Tests annotations provide the JRunner additional information about how to present test metadata.
Filtering and Ordering Parameters
A typical test class includes a series of test methods; each method uses a subset of test class members. In order for the test to signal the JRunner, the required parameter for the test is should be defined in the **“@TestProperties“** annotation as value for the **“paramsInclude”** key.

*Filtering and Ordering Code Example*

~~~~~JAVA
package com.aqua.services.multiuser;

import java.io.File;

import org.junit.Test;

import jsystem.framework.ParameterProperties;
import jsystem.framework.TestProperties;
import junit.framework.SystemTestCase4;

/**
 * Params include example
 */
public class TestParamsIncludeExample extends SystemTestCase4 {
	private String pingDestination;
	private int packetSize;
	private File folder;

	@Test
	@TestProperties(paramsInclude = { "pingDestination", "packetSize" })
	public void testPing() throws Exception {
		report.report("Test ping");
	}

	@Test
	@TestProperties(paramsInclude = { "folder" })
	public void testCompareFolder() throws Exception {
		report.report("Test compare folder");
	}

	public String getPingDestination() {
		return pingDestination;
	}

	@ParameterProperties(description = "Destination of ping operation")
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}

	public int getPacketSize() {
		return packetSize;
	}

	@ParameterProperties(description = "Size of packet which will be sent in ping message.")
	public void setPacketSize(int packetSize) {
		this.packetSize = packetSize;
	}

	public File getFolder() {
		return folder;
	}

	public void setFolder(File folder) {
		this.folder = folder;
	}
}
~~~~~

## JRunner Filtering and Ordering Example
Under the **“General”** tab, the two items in the **“Name”** column that appear are the, **“Ping Destination”** and **“Packet Size”** string items that were **“included”** in the previous code example.

[[images/clip_image01542.jpg]]

**Note:** The parameter folder does not appear in the test parameters list.

## Compare Folder Test in JRunner

[[images/clip_image01742.jpg]]

**Note:** In the above screenshot, only the **“parameter”** folder appears in the list of test parameters.

Instead of the **“paramsInclude”** key the test author can use the **“paramsExclude”** key that instructs the JRunner which parameters to exclude from parameters list.

**Note:** If both annotations are used the “paramsInclude” is ignored.

## Test Description
As illustrated in the previous examples the tests appear in the scenario with the **“class name”** and **“method name”**.

In certain cases there is a requirement for the scenario to be more descriptive. This can be achieved by implementing the **“@TestProperties”** annotation.

*Code Example*

~~~~~JAVA
package com.aqua.services.multiuser;

import jsystem.framework.ParameterProperties;
import jsystem.framework.TestProperties;
import junit.framework.SystemTestCase4;

import org.junit.Test;

/**
 * TestProperties annotation example.
 */
public class TestPropertiesAnnotationExample extends SystemTestCase4 {
	private String pingDestination;
	private int packetSize;

	@Test
	@TestProperties(name = "Pings to destination ${pingDestination}", paramsInclude = {
			"pingDestination", "packetSize" })
	public void testPing() throws Exception {
		report.report("Test ping");
	}

	public String getPingDestination() {
		return pingDestination;
	}

	@ParameterProperties(description = "Destination of ping operation")
	public void setPingDestination(String pingDestination) {
		this.pingDestination = pingDestination;
	}

	public int getPacketSize() {
		return packetSize;
	}

	@ParameterProperties(description = "Size of packet which will be sent in ping message")
	public void setPacketSize(int packetSize) {
		this.packetSize = packetSize;
	}
}
~~~~~

## JRunner GUI Representation
The scenario panel on the left shows the scenario tree, the test does not appear with its **“class name”** and **“method name”**, the description of the test appears as written by the test author.

[[images/clip_image01942.jpg]]

**Note:** If the user changes the ping destination IP and refreshes the JRunner, test description in the scenario will also refresh itself.
