The Cruise Console application is a simple demo for testing the engine. The code requires Cruise Service engine (CSE) which is included as a jar. To access the CSE source, pull down the '[Cruise](https://github.com/stevechappell2000/cruise)' code.

The Demo runs a sample JSON file called getDate;
````

{"Application":
	{
	    "parameters": {
	        "name": "CruiseDirector",
	        "id": "Generated"
	    },
	    "services": [
	        {
	            "parameters": {
	                "pluginName": "CruiseCorePlugin",
	                "action": "getSystemDate",
	                "timeZone": "UTC",
	                "service": "~UUID"
	            }
	        }
	    ],
	    "credentials": {
	        "parameters": {
	            "username": "admin",
	            "password": "admin"
	        }
	    }
	}
}
````
The structure above is used for CSE requests. You must supply;
<ul>
 <li>Application and Parameters (just the two are required, but they can have any value). 
 <li>Credentials with the username and password parameters. You can (should) override and implement your own. The default validation class understand Admin/Admin as valid user credentials.
 <li>An array of Services. These are the actions supported by whatever plugins you include. The CSE support2 two actions, so (getSystemDate and Info) so no plugins are required for this test.
</ul>

The main function of cruiseConsole is simply;
````
public class App 
{
    public static void main( String[] args )
    {   System.out.println("STARTING");
        Runner r = new Runner();
        r.go("C:\\eclipse\\workspace\\console\\getdate.json");
    }

}
````
...and the Runner class is simply;
````
package com.cruise.plugins.cruiseConsole;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;

import com.corecruise.cruise.SessionObject;
import com.corecruise.cruise.SessionObjectJSON;
import com.corecruise.cruise.services.interfaces.PluginClientInterface;
import com.corecruise.cruise.services.utils.Services;
import com.corecruise.cruise.testharness.ValidateUser;


public class Runner implements PluginClientInterface{
	ValidateUser vu = null;
	SessionObjectJSON so = null;
    public Runner() {
    	if(null == vu) {
    		//Boiler plate
    		//create validation object
			vu = new ValidateUser();
			//do validation
			vu.initializeValidation();
			//create a sessionObject
			so = new SessionObjectJSON();
    	}
    }
    public boolean go(String filename) {
    	boolean ret = false;
    	try {
    		
    		
    		//read the file (JSON) actions
    		String x = new String(Files.readAllBytes(Paths.get(filename)));
    		//using the SessionObject, execute the JSON actions
			ret = so.go(this, vu, x,false);
			
			try {
				System.out.println(so.getResponseJSONPP());
			} catch (Exception e) {
				e.printStackTrace();
			}
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return ret;
    }
	public boolean PreProcess(SessionObject sessionObject, Services service) {
		// TODO Auto-generated method stub
		return true;
	}

	public boolean PostProcess(SessionObject sessionObject, Services service) {
		// TODO Auto-generated method stub
		return true;
	}

	public void ProcessingError(SessionObject sessionObject) {
		// TODO Auto-generated method stub
		
	}

}

````