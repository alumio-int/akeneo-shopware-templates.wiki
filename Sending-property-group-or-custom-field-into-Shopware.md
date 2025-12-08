# Description 

In Alumio, go to **"Integrations → Route → Synchronize Property Group or Custom Field - from Akeneo Attribute"**
Then go to the outgoing **"Shopware - Send - Property Group or Custom Field"**.

This Outgoing will transform the Alumio Base attributes into a Shopware property group when it has options and a custom field when it does not.

There are transformers inside the Outgoing configuration. You can begin by selecting which attributes should be processed by the **“Shopware – Check and Send – Property Group or Custom Field”** transformer.

### Shopware - Check and send - Property Group or Custom Field
* This transformer will check what kind of attribute to determine the Shopware property group when it has options and a custom field when it does not.

### Shopware - Convert - Config label - from Alumio Base Localizations
* This transformer will make the Shopware config label from Alumio Base Localizations.

### Shopware - Custom field set - Create and send
* This transformer will prepare a custom field set where the field set will be created, and continue to call transformer **"Shopware - Check and send - Custom field"** for real creation.

### Shopware - Check and send - Custom field
* This transformer will check the custom field from the previous iteration and decide to create a new one or update the existing.

### Shopware - Prepare convert - Translations - from Alumio Base localizations
* Create Shopware translations from Alumio's base localizations.

### Shopware - Prepare convert - Property Group Options - From Alumio Base Attribute Options
* Preparing Shopware property group options from Alumio base attribute options.

### Shopware - Convert - Property group - from Alumio Base Attribute
* This transformer will convert the property group from Alumio base attributes and previous preparation.

### Shopware - Check and send - Property group
* This transformer will check the property group from the previous iteration and decide to create a new one or update the existing.
