# Description

This section will explain how to properly sync all categories from Akeneo into the Shopware System.
The step to do this is by:
1. [Fetching categories from Akeneo](https://github.com/alumio-int/akeneo-shopware-templates/wiki/Fetching-categories-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Categories"**.
2. [Sending category into Shopware](https://github.com/alumio-int/akeneo-shopware-templates/wiki/Sending-categories-to-Shopware) by running the Route **"Synchronize Categories - from Akeneo into Shopware"** and the Outgoing **"Shopware - Send - Category"**.

You can make this automatically using the scheduler in [Automatic categories synchronization setup
](https://github.com/alumio-int/akeneo-shopware-templates/wiki/Automatic-categories-synchronization-setup).

The data flow between systems is as follows:
* A category created or updated inside the  Akeneo system. (Settings -> Categories)
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Categories"** and creates a task.
* Alumio processed the task data to be suited to Shopware using the Outgoing **"Showpare - Send - Category"**.
* The data is further sent into Shopware as a category. (Categories -> Category list)

An example of the payload to Shopware looks like this:
<img width="616" height="390" alt="image" src="https://github.com/user-attachments/assets/6092e41c-ecdb-4a2b-8403-a6900ef661da" />
