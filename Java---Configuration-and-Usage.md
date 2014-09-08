Types and Global Usage
======================
To obtain an instance of the API you use the <tt>EgoiApiFactory.getApi()</tt> method, which receives a single argument of type <tt>EgoiApiFactory.EgoiProtocol</tt>, specifying the protocol to be used for the request.

The supported protocols at the time being are:
* Soap
* Rest
* XmlRpc

The following example, obtains an instance of the API and retrieves the Contact Lists associated with the Api Key:

```java
package com.egoi.api.wrapper.examples;

import com.egoi.api.wrapper.api.EgoiApi;
import com.egoi.api.wrapper.api.EgoiMap;
import com.egoi.api.wrapper.api.EgoiMapList;
import com.egoi.api.wrapper.impl.EgoiApiFactory;
import com.egoi.api.wrapper.impl.EgoiApiFactory.EgoiProtocol;

public class Main {

        static final String ApiAccessKey = "<api key>";

        public static void main(String[] args) throws Exception {
                // Request the EgoiApi instance for the Soap Protocol
                // Pass no argument to the getApi() method to use the
                // default Protocol
                EgoiApi api = EgoiApiFactory.getApi(EgoiProtocol.Soap);
                
                EgoiMap arg = new EgoiMap();
                arg.put("apikey", ApiAccessKey);
                
                EgoiMapList lists = api.getLists(arg);
                for(EgoiMap list : lists) {
                        // Do something with the list
                }
        }

}
```