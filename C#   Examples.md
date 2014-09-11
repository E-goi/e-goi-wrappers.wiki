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