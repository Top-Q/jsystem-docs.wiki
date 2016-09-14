# Parameter Provider

In some cases, the basic parameterization abilities of JSystem are not enough and there is a need for more complex parameters. For example, in cases we would like to expose a Java object as parameter to the user. In this cases, the **Parameter Providers** can come to our aid.

## Generic Object Parameter Provider

Parameter probiders can expose any Java bean to the user. Java bean is simply a Java class with public, no argument constructor and all it fields are private and are exposed using standard getters and setters.

````Java
public class Account {

	public enum Gender {
		MR, MRS
	}

	private Gender option;

	private String firstName;

	private String lastName;

	private int id;

	public Gender getOption() {
		return option;
	}

	public void setOption(Gender option) {
		this.option = option;
	}

	public String getFirstName() {
		return firstName;
	}

	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}

	public String getLastName() {
		return lastName;
	}

	public void setLastName(String lastName) {
		this.lastName = lastName;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

}
````

To expose to the user parameter from the above class, we need to add it like any other parameter to our test class, but we will also need to add annotation to specify the specific provider that need to be used. 

````Java
public class ParameterProvidersExample extends SystemTestCase4{
	
	
	private Account account;
	
	/**
	 * Test with parameter provider
	 */
	@Test
	@TestProperties(name = "Test with parameter provider", paramsInclude = { "account", "accountArr" })
	public void testWithParameterProvider() {
		report.report(account.getFirstName());
	}
	
	@UseProvider(provider = jsystem.extensions.paramproviders.GenericObjectParameterProvider.class)
	public void setAccount(Account account) {
		this.account = account;
	}
	
	public Account getAccount() {
		return account;
	}


}
````
When the user will click on the parameter from the JSystem GUI, JSystem will perform reflection on the Bean class and will expose a dialog to the user with all the class fields.


[[images/ParameterProviders/generic_object_parameter_provider.png]]



## Object Array Parameter Provider

You can also expose array of objects by using the **Object Array Parameter Provider** instead of the **Generic Object Parameter Provider**

````Java
public class ParameterProvidersExample extends SystemTestCase4{
	
	
	private Account[] accountArr;
	
	/**
	 * Test with parameter provider
	 */
	@Test
	@TestProperties(name = "Test with parameter provider", paramsInclude = { "account", "accountArr" })
	public void testWithParameterProvider() {
		report.report(Arrays.toString(accountArr));
	}
	
	public Account[] getAccountArr() {
		return accountArr;
	}

	@UseProvider(provider = jsystem.extensions.paramproviders.ObjectArrayParameterProvider.class)
	public void setAccountArr(Account[] accountArr) {
		this.accountArr = accountArr;
	}


}

````

[[images/ParameterProviders/object_array_parameter_provider.png]]