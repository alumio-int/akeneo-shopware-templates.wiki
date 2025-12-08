# Description 

The task that was created through Incoming "Akeneo - Fetch - Categories" will then be processed further by the Route "Synchronize Categories - from Akeneo into Shopware" and will be sent using this Outgoing.

This Outgoing will transform the Alumio Base Categories into Shopware one and check to create or update the category with the data from the Outgoing previous iteration.

The sending in the Outgoing will be processed by the transformer:
1. Shopware - Prepare convert - Translations from Alumio Base.
2. Shopware - Prepare convert - Category - Parent from Alumio Base Category.
3. Shopware - Convert - Category from Alumio Base Category.
4. Shopware - Check and send - Category.

### Shopware - Prepare convert - Translations from Alumio Base.
  * This transformer will create Shopware translations from Alumio localization.

### Shopware - Prepare convert - Category - Parent from Alumio Base Category.
  * This transformer will check the parent and map it into the Shopware id.

### Shopware - Convert - Category from Alumio Base Category.
  * This transformer will finally convert the Category from Alumio Base into Shopware.

### Shopware - Check and send - Category.
  * This transformer will check the current Shopware category id from the previous iteration of this transformer to determine whether we need to create or update the category in the Shopware System.
  * Example of creation payload will look like this:

<img width="616" height="390" alt="image" src="https://github.com/user-attachments/assets/6092e41c-ecdb-4a2b-8403-a6900ef661da" />


