# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Attributes"**

This incoming will create a task inside Alumio with data structured as an Alumio base attribute.
There are transformers inside this Incoming before processing this attribute:
1. Akeneo - Prepare convert - Labels - To localization.
2. Akeneo  - Check and fetch - Attribute options.
3. Akeneo - Convert - Attribute - To Alumio Base Attribute.
4. Akeneo - Map - Type code - To Alumio Base code.
5. Akeneo - Filter previous - Attribute.

### Akeneo - Prepare convert - Labels - To localization
* This transformer will prepare the labels in Alumio Base.

### Akeneo  - Check and fetch - Attribute options
* This transformer will fetch the options from the attribute options when the attribute type is a simple select or multiselect.
* This transformer will fetch the options from the entity records when the attribute type is reference entity or reference entity 

### Akeneo - Convert - Attribute - To Alumio Base Attribute
* This transformer will convert the attribute structure into Alumio Base.

### Akeneo - Map - Type code - To Alumio Base code
* This transformer will convert the attribute code value into Alumio Base.

### Akeneo - Filter previous - Attribute
* This transformer will filter the Attribute from the previous iteration to avoid duplication.