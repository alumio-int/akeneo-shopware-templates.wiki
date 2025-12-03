# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Attributes"**

This incoming will create a task inside Alumio with data structured as Alumio base attribute.
There some transformer inside this Incoming before to process this family:
1. Akeneo - Fetch - Attribute by code.
2. Akeneo - Prepare convert - Labels - To localization.
3. Akeneo  - Check and fetch - Attribute options.
4  Akeneo - Convert - Attribute - To Alumio Base Attribute.
5. Akeneo - Map - Type code - To Alumio Base code.
6. Akeneo - Filter previous - Attribute.

### Akeneo - Fetch - Attribute by code 
* This transformer will fetch the attribute data from Akeneo.

### Akeneo - Prepare convert - Labels - To localization
* This transformer will prepare the labels in Alumio Base.

### Akeneo  - Check and fetch - Attribute options
* This transformer will fetch the options from the attribute options when the attribute type is simple select or multiselect.
* This transformer will fetch the options from the entity records when the attribute type is reference entity or reference entity 

### Akeneo - Convert - Attribute - To Alumio Base Attribute
* This transformer will convert the attribute structure into Alumio Base.

### Akeneo - Map - Type code - To Alumio Base code
* This transformer will convert the attribute code value into Alumio Base.

### Akeneo - Filter previous - Attribute
* This transformer will filter Attribute from the previous iteration to avoid duplication.