# Advanced Test Parameter Customization

The test author can manipulate the parameters panel dynamically. The dynamic controls include:
* Defining dependencies between parameters.
* Changing the parameter descriptions according to their value.
* Changing tab grouping dynamically.

These dynamic controls are achieved by implementing the *public void handleUIEvent(HashMap<String,Parameter> map,String methodName)* method.

The **“handleUIEvent”** method is called by the framework whenever the user makes a change to one of the parameters.

This method receives the **“HashMap<String,Parameter> map”** of the test method parameters the key is the parameter name as it appears in the parameters panel and the value is a **“Parameter”** object that represents the parameter.

By operating on the parameter instance the programmer can enable and or disable parameters, change its description, tab grouping, type and value.

*Test Parameters Customization Code Example*
The code is an example of the Implementation of the **“handleUIEvent”** method.

~~~~JAVA
package com.aqua.services.multiuser;

import java.io.File;
import java.util.HashMap;

import jsystem.framework.TestProperties;
import jsystem.framework.scenario.Parameter;
import junit.framework.SystemTestCase4;

import org.junit.Test;

public class DynamicUpdateDemonstration extends SystemTestCase4 {

	private File file;
	private File file2;
	private boolean recursive = true;

	/**
	 * Compares the content of files
	 * <code>file1</code>,<code>file2</code>. If file
	 * and file2 are folders compares the content of the files in the folders.
	 * Additional folder comparison parameters: recursive - whether to do a
	 * recursive compare. between the folders
	 */
	@Test
	@TestProperties(name = "Compares the content of folders ${file},${file2}")
	public void testCompareFiles() throws Exception {
	}

	/**
	 * public void handleUIEvent(HashMap<String,Parameter> map,String
	 * methodName) throws Exception {
	 * 
	 * if (file2Object.exists() && file2Object.isDirectory() &&
	 * fileObject.exists() && fileObject.isDirectory()){
	 */
	 @Override
         public void handleUIEvent(HashMap<String, Parameter> map, String methodName) throws Exception {
		Parameter fileParameter = map.get("File");
		Parameter file2Parameter = map.get("File2");
		Parameter recursiveParameter = map.get("Recursive");
		if (fileParameter.getValue() == null) {
			fileParameter.setValue("");
		}
		if (file2Parameter.getValue() == null) {
			file2Parameter.setValue("");
		}
		File fileObject = new File(fileParameter.getValue().toString());
		File file2Object = new File(file2Parameter.getValue().toString());
		/**
		*
		*/
		if (fileObject.isDirectory()) {
			fileParameter.setDescription("Source folder");
		} else {
			fileParameter.setDescription("Source file");
		}

		if (file2Object.isDirectory()) {
			file2Parameter.setDescription("Source folder");
		} else {
			file2Parameter.setDescription("Source file");
		}
		/**
		*
		*/
		if (file2Object.exists() && file2Object.isDirectory() && fileObject.exists() && fileObject.isDirectory()) {
			recursiveParameter.setEditable(true);
		} else {
			recursiveParameter.setEditable(false);
		}
	}

	public File getFile() {
		return file;
	}

	public void setFile(File file) {
		this.file = file;
	}

	public File getFile2() {
		return file2;
	}

	public void setFile2(File file2) {
		this.file2 = file2;
	}

	public boolean isRecursive() {
		return recursive;
	}

	public void setRecursive(boolean recursive) {
		this.recursive = recursive;
	}
}
~~~~

### DynamicUpdateDemonstration Test Class
The **”DynamicUpdateDemonstration”** class contains one test method: the **“testComapreFiles”** this test case gets two parameters, file and file2 as they appear in the previous code example in lines “08” and “09”.
The description of each file parameter that points to a directory is the **“Source folder”**, if it points to a file or to a non existing file, the description will be **“Source file”**. If both file parameters point to directories, the recursive parameter is enabled, otherwise it is disabled.

## Understanding the “handleUIEvent” Method Implementation
The following code examples helps explain the implementation of the **“handleUIEvent”** method, as it appears in the previous code example.

The code demonstrates the map retrieval function of the **“File”** and **“File 2”** Parameter instance representing each test parameter.

~~~~JAVA
Parameter fileParameter = map.get("File");
Parameter file2Parameter = map.get("File2");
Parameter recursiveParameter = map.get("Recursive");
~~~~

If the value of files is “null” the code automatically replaces it with empty string.

~~~~JAVA
if (fileParameter.getValue() == null){
	fileParameter.setValue("");
}
if (file2Parameter.getValue() == null){
	file2Parameter.setValue("");
}
~~~~

If the file parameter points to a directory set description such as **“Source folder”** if the directory is not present or it does not exist it is set it to **“Source file”**

~~~~JAVA
 if (fileObject.isDirectory()){
       fileParameter.setDescription("Source folder");
}else {
       fileParameter.setDescription("Source file");
}
if (file2Object.isDirectory()){
       file2Parameter.setDescription("Source folder");
}else {
       file2Parameter.setDescription("Source file");
}
~~~~

If both the file parameters point to a directory then the code sets the recursive parameter to be editable if not it is disabled.

~~~~JAVA
if (file2Object.exists() && file2Object.isDirectory() && fileObject.exists() && fileObject.isDirectory()){
       recursiveParameter.setEditable(true);
}else {
       recursiveParameter.setEditable(false);
}
~~~~
