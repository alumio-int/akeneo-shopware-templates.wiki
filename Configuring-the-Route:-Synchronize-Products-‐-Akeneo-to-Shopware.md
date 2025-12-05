# Description

In the Route "Synchronize Products - Akeneo to Shopware", There is nothing to setup for Route. Everything will be automatically converted from Alumio Base Product schema to Shopware Product schema.

## List of Transformers

There're quite a list of transformers that used for the Incoming and Outgoing part. You can check table below to see the descriptions and the purpose of the transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Synchronize Products - Akeneo - Fetch Variant Options | Transformer to fetch variant properties from Akeneo |
| Transformer: Akeneo to Shopware - Products - Filter By Previous storage entities | Transformer to filter the previous stored entities Akeneo Products. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Shopware - Product - Setup Configurations  | Setup for the Shopware outgoing |
| Transformers: Shopware - Product - Convert from Alumio Base Product - Conditional - Base Mapping  | This Transformer Checks Whether the product retrieved has children or not before mapping. |
| Shopware - Product - Convert from Alumio Base Product - Conditional - create payloads  | Transformer to build and prepare the payload for products |
| Shopware - Product - Create or Update | Send the Products into Shopware (Wrapper) when there are children in the Akeneo product |
