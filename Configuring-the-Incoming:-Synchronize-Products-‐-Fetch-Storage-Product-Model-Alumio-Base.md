# Description
In the Incoming section of data synchronization from the Alumio schema to the Shopware system, for the first run, minimal setup is required. The key configuration to adjust is to make sure that the delta storage is empty inside this transformer, "Akeneo to Shopware - Products - Filter By Previous storage entities".

* Navigate to Incoming and locate the  **“Synchronize Products - Akeneo to Shopware - Fetch Storage Product Model Alumio Base”** configuration.

* Open the transformer inside the incoming configurations "Akeneo to Shopware - Products - Filter By Previous storage entities".

![image](https://github.com/user-attachments/assets/b6319fe9-2970-4e02-9aaa-ff02d00a61df)

* Go to the storage “Akeneo to Shopware - Products - Delta Storage”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to Shopware.