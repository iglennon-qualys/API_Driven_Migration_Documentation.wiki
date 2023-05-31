This library contains functions to export and import Option Profiles

```text
NAME
    QualysOptionProfileProcessor

FUNCTIONS
    exportOptionProfiles(source_api: QualysAPI.QualysAPI)
        Exports all Option Profiles from a subscription

        Parameters:
            source_api:         An object of the class QualysAPI

        Returns:
            response:           A document of the type xml.etree.ElementTree.Element containing the full API response

    importOptionProfiles(target_api: QualysAPI.QualysAPI, optionprofiles: xml.etree.ElementTree.Element)
        Imports Option Profiles to a subscription

        Parameters:
            target_api:         An object of the class QualysAPI

        Returns:
            response:           A document of the type xml.etree.ElementTree.Element containing the full API response

    responseHandler(response)

```