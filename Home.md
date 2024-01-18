Welcome to the kecak-plugins-data-grid wiki!

# Data Grid Element

## Description

Create __Header__ - __Detail__ data relations between 2 form.

## Plugin Properties

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/0c37b806-6e99-4393-8476-de352ae5fad6)
 
* ID - Element's ID

* _Label_ - Element's label

* _Form_ - Structure for __Detail__ data

* _Columns_ - Columns definition which will be shown grid table in __Header__ form.

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/62fe91e0-e2fa-42c4-9dd4-ba8c74b343b5)

* _Validator_ - Multirow validator, validator when the __Header__ form is being submitted

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/4c018606-0e91-411b-b3e8-4e4c1a91bc8d)

* _Store Binder_ - default __Data Grid Binder__, Multi-row Form Binder, how __Child__ data adre going to be stored in DB 

* _Load Binder_ - default __Data Grid Binder__, Multi-row Form Binder, how __Child__ data are going to be loaded from DB

## Example

1. Create __Detail__ form.

2. Put _Data Grid Foreign Key_ element and set element's _ID_ 

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/5e8fbb94-e5f0-4cb7-a113-9517e3c35a78)


![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/e851a040-ada7-4bc6-bd3f-5c4efc5ac4b8)

3. Create __Header__ form.

4. Choose property _Form_ as __Detail__ form as created in step #1.

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/41ad1e55-8a69-4fc4-9f15-8d36a225432a)

5. Determine how __Detail__ form data is going to be loaded and stored in database by choosing _Load & Store Binder_

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/ed8befb6-9a8f-4ea1-be73-74967bf0af93)

6. Set _Form_ and _Foreign Key_ properties in Load & Store Binder

![image](https://github.com/kinnara-digital-studio/kecak-plugins-data-grid/assets/5206195/c2a2ff6a-9687-4467-84dc-053239754598)
