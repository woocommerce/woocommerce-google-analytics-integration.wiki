**:warning: :building_construction: This feature is still under development in https://github.com/woocommerce/woocommerce-google-analytics-integration/pull/425** 

In general, we do not have the capacity to support integration with so many the extensions in the wild.

That's why we stick to [WP Consent API](https://wordpress.org/plugins/wp-consent-api/), which should act as somewhat of a "standard" API for others to integrate.
We have synthetic WP Consent API checks in our automated and [manual](https://github.com/woocommerce/woocommerce-google-analytics-integration/wiki/General-Testing#12-wp-consent-api-integration) testing.

However, to ensure it delivers real value to merchants, we would like to check that there is an extension serving the UI that works over WP Consent API integration.

### [Complianz](https://wordpress.org/plugins/complianz-gdpr/) setup

1. Install GA4W
2. Set Google Analytics Tracking Id `/wp-admin/admin.php?page=wc-settings&tab=integration&section=google_analytics` 
3. Install WP Consent API & Complianz 
   ```sh
   wp plugin install wp-consent-api --activate
   wp plugin install complianz --activate
   ```
   (optional) you can test it also with the Autoptimize plugin `wp plugin install autoptimize  --activate`
4. Set up Complianz through its wizard (`/wp-admin/admin.php?page=complianz#wizard`) using GDPR preset and all defaults, "Show Consent Banner: Yes", "Enable cookie and script blocker: No".


### [Cookiebot by Usercentric](https://wordpress.org/plugins/cookiebot) setup

1. Install GA4W
2. Set Google Analytics Tracking Id `/wp-admin/admin.php?page=wc-settings&tab=integration&section=google_analytics` 
3. Install WP Consent API & Cookiebot 
   ```sh
   wp plugin install wp-consent-api --activate
   wp plugin install cookiebot --activate
   ```
   (optional) you can test it also with the Autoptimize plugin `wp plugin install autoptimize  --activate`
4. Go through the registration process on `/wp-admin/admin.php?page=cookiebot`. 
5. Obtain “Domaing group ID” from the registration process, or read it from `https://admin.cookiebot.com/domain-groups?page=1`
6. Fill it in `/wp-admin/admin.php?page=cookiebot_settings` and save the changes

#### [GDPR Cookie Compliance](https://wordpress.org/plugins/gdpr-cookie-compliance/) setup

1. Install GA4W
2. Set Google Analytics Tracking Id `/wp-admin/admin.php?page=wc-settings&tab=integration&section=google_analytics` 
3. Install WP Consent API & GDPR Cookie Compliance 
   ```sh
   wp plugin install wp-consent-api --activate
   wp plugin install gdpr-cookie-compliance --activate
   ```
   (optional) you can test it also with the Autoptimize plugin `wp plugin install autoptimize  --activate`
4. Enable the "Reject button" in the settings `/wp-admin/admin.php?page=moove-gdpr&tab=banner-settings` (to be have UI to reject all)
5. Enable the "Flotaing button" `/wp-admin/admin.php?page=moove-gdpr&tab=floating-button` (to get UI to update consent)
6. Enable the "3rd party cookies" `/wp-admin/admin.php?page=moove-gdpr&tab=third-party-cookies` (`marketing`)
7. Enable the "Additional cookies" `/wp-admin/admin.php?page=moove-gdpr&tab=advanced-cookies` (`statistics`)

#### Testing 

1. Open https://tagassistant.google.com/ (TA) for your test domain
2. Add an item to the cart
3. Check in TA that the event was hit but w/o consent 

   ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/8b45de07-f826-4cda-ac8c-096475300cb5)
4. Grand some consents 

    ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/a70adaac-21e5-4409-846c-b679f84d8333)
5. Check that the update was tracked

    ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/c5404545-95cf-4aa9-985c-2927c4c37208)   

6. Add item to the cart
7. Check that this time, it was hit with consent

    ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/9c31b7fc-81ae-4f20-bc03-373b20491bc2)
8. Reload the page
9. Check that the default denies are updated with the opt-in consent is before the `view_item_list` event

    ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/b0f9bf0c-a525-4f72-903f-42ca526a225e)
10. Update content using UI banner again

    ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/76502f71-57de-455a-a455-39c816cefc9a)
    ![image](https://github.com/woocommerce/woocommerce-google-analytics-integration/assets/17435/52d5d6d5-afd3-4f90-a6f3-4afcf67582ca)
11. Add the item to the cart and check that the update consent is propagated to the `add_to_cart` event.






