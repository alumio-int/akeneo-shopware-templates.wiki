In Alumio, go to "Integrations → Incoming → Shopware - Fetch - Language"

To ensure accurate multilingual data synchronization between Akeneo and Shopware, it is essential to fetch the list of languages configured in Shopware and map them against the locale codes defined in Akeneo. Shopware identifies languages using UUID-based language IDs, while Akeneo uses ISO locale codes such as en_US, de_DE, or fr_FR. Because these systems use different identifiers, the integration must first retrieve all languages from Shopware via the Admin API (GET /api/language) and read the associated locale.code value. Once the Shopware locale code is obtained, it can be matched with Akeneo’s locale code, allowing the integration to send translated data under the correct languageId in Shopware’s translations payload. Without this incoming configuration, translations from Akeneo cannot be correctly aligned with the corresponding languages in Shopware.

This Incoming would need to be run once before any Sync happened or whenever there is a new language added to the Shopware system.

<img width="1612" height="852" alt="image" src="https://github.com/user-attachments/assets/8d1f0b7d-1a48-49c7-b991-470951787b2e" />

### Shopware - Fetch - Locale
* This transformer will fetch the Shopware locale for getting the locale code.

### Shopware - Update storage - Locale
* This transformer will update Alumio storage with Shopware locale id base on the locale code.

