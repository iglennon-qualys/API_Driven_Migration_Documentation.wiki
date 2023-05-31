This library contains functions to export and import subscription configurations

```text
NAME
    QualysSubscriptionProcessor

FUNCTIONS
    exportSubscriptionConfig(api: QualysAPI.QualysAPI)
        Export all subscription configuration settings

        Parameters:
            api:            An object of the class QualysAPI

        Returns:
            response:       A document of type xml.etree.ElementTree.Element containing the full XML API response

    importSubscriptionConfig(api: QualysAPI.QualysAPI, configxml: xml.etree.ElementTree.Element)
        Import subscription configuration settings from XML obtained by exportSubscriptionConfig()

        Parameters:
            api:            An object of the class QualysAPI
            configxml:      An XML document of type xml.etree.ElementTree.Element as obtained by getSubscriptionConfig()

        Returns:
            response:       A XML document of type xml.etree.ElementTree.Element containing the full API response

```