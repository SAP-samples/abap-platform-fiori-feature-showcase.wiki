A few issues have been identified and the corrections will be available in future releases:

* SAP Horizon theme is currently not the default. You can however change the theme by adding URL parameter **sap-theme=sap_horizon**
* Header Facet is currently editable, but this will be changed so that the fields in header cannot be edited but will be shown in full
* The region field in Location Subsection (#Location) is connected to the country field. When selecting the region via value help, the ID of the country is updated, however the country name is not. The value is updated though after saving the instance.
* The value in Harvey Micro Chart (#HarveyMicroChart) has the format `x.x K` while the maximum value does not.
* In edit mode, when one selects instance(s) in section Child Entity (1..n)(#OPTable) of the object page, the Action Overload button is disabled. Only a refresh of the page will enable the button again
* When creating a child instance via the normal Create button, the validation of percentage is not automatically triggered