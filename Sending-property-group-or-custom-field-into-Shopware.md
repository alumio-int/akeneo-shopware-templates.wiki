# Description 

In Alumio, go to **"Integrations → Route → Synchronize Property Group or Custom Field - from Akeneo Attribute"**
Then go to the outgoing **"Shopware - Send - Property Group or Custom Field"**.

This Outgoing will transform the Alumio Base attributes into Shopware property group when it has options and custom field when it has not.

There some transformer inside this outgoing to send start by deciding which the attributes by the transformer **"Shopware - Check and send - Property Group or Custom Field"**

### Shopware - Check and send - Property Group or Custom Field
* This transformer will check what kind attribute to determine Shopware property group when it has options and custom field when it has not.

### Shopware - Convert - Config label - from Alumio Base Localizations
* This transformer will make Shopware config label from Alumio Base Localizations.

### Shopware - Custom field set - Create and send
* This transformer will prepare custom field set that where the field set will be created and continue to call transformer **"Shopware - Check and send - Custom field"** for real creation.

### Shopware - Check and send - Custom field
* This transformer will check custom field from previous iteration and decided to create a new one of update existing.

### Shopware - Prepare convert - Translations - from Alumio Base localizations
* Create Shopware translations from Alumio base localizations.

### Shopware - Prepare convert - Property Group Options - From Alumio Base Attribute Options
* Preparing Shopware property group options from Alumio base attribute options.

### Shopware - Convert - Property group - from Alumio Base Attribute
* This transformer will convert property group from Alumio base attributes and previous preparation.

### Shopware - Check and send - Property group
* This transformer will check property group from previous iteration and decided to create a new one of update existing.
