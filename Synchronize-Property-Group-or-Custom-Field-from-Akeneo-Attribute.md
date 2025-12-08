# Description

This section will explain how to properly sync all families and attributes from Akeneo into the Shopware property group or custom field.

Akeneo and Shopware use fundamentally different data models, which means attributes cannot be transferred directly from one system to the other without structural mapping. Akeneo stores product information as flexible, typed attributes, while Shopware organizes similar data into property groups for filterable or variant-defining attributes and custom fields for additional descriptive or technical information. To preserve functionality such as storefront filtering, variant generation, and multilingual attribute display, Akeneo attributes must be transformed into the appropriate Shopware structures. Simple-select and multi-select attributes that influence product selection or filtering are mapped into Shopware property groups and options, whereas informational, numeric, or free-text attributes are mapped into Shopware custom fields. This mapping ensures that data from Akeneo is represented correctly within Shopware’s ecosystem and behaves consistently in product listings, filters, and detail pages.

The step to do this is by:
1. [Fetching attributes from Akeneo](https://github.com/alumio-int/akeneo-shopware-templates/wiki/Fetching-attributes-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Attributes"**.
2. [Sending property group or custom field into Shopware](https://github.com/alumio-int/akeneo-shopware-templates/wiki/Sending-property-group-or-custom-field-into-Shopware) by running the Route **"Synchronize Property Group or Custom Field - from Akeneo Attribute"** and the Outgoing **"Shopware - Send - Property Group or Custom Field"**.

You can make this at once using the scheduler in [Automatic product types synchronization setup](https://github.com/alumio-int/akeneo-shopware-templates/wiki/Automatic-product-types-synchronization-setup).