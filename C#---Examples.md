### Adding Subscribers in Bulk

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System;
using Egoi;

namespace EgoiApiTest
{
    class Program
    {

        const String APIKEY = "...";

        static EgoiMap createSubscriber(String firstName, String lastName, String email)
        {
            EgoiMap subscriber = new EgoiMap();
            subscriber.Add("first_name", firstName);
            subscriber.Add("last_name", lastName);
            subscriber.Add("email", email);
            return subscriber;
        }

        static void Main(string[] args)
        {

            EgoiMapList subscribers = new EgoiMapList();
            subscribers.Add(createSubscriber("Luís", "Lobo", "lobo@e-goi.com"));
            subscribers.Add(createSubscriber("Ernesto", "Ferreira", "eferreira@e-goi.com"));

            EgoiMap subscribersBulk = new EgoiMap();
            subscribersBulk.Add("apikey", APIKEY);
            subscribersBulk.Add("listID", 8);
            subscribersBulk.Add("compareField", "email");
            subscribersBulk.Add("subscribers", subscribers);

            EgoiApi api = EgoiApiFactory.getApi();
            EgoiMap result = api.addSubscriberBulk(subscribersBulk);
            Console.WriteLine(result);
            // Forces the console to keep open
            Console.ReadKey();

        }
    }
}

```

### Fetching multiple subscribers with filtered fields
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System;
using Egoi;

namespace EgoiApiTest
{
    class Program
    {

        const String APIKEY = "...";
        public static EgoiApiRestImpl egoiInstance = EgoiApiRestImpl.getInstance();

        static void Main(string[] args)
        {

            EgoiMap parameters = new EgoiMap();
            EgoiList subscribers = new EgoiList();
            EgoiList fields = new EgoiList();

            parameters.Add("apikey", apiKey);
            parameters.Add("listID", 3);

            fields.Add("UID");
            fields.Add("EMAIL");

            subscribers.Add("c87fd64ee8");
            subscribers.Add("4076dcb0ca");

            parameters.Add("fields", fields);
            parameters.Add("subscriber", subscribers);

            EgoiMapList response = egoiInstance.subscriberData(parameters);
            Console.WriteLine(response);

        }
    }
}

```
