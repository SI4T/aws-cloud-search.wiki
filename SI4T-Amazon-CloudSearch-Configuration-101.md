This section is meant as a quick start guide to setup SI4T / Amazon CloudSearch on the Tridion Deployer.

For defining Amazon CloudSearch domain index fields, you can use the script provided by the DXA Search module downloadable here https://community.sdl.com/developers/tridion_developer/m/mediagallery/1180/download, folllow the documentation http://docs.sdl.com/LiveContent/content/en-US/SDL%20DXA-v2/GUID-5FBF80AB-602D-40AD-BEB5-59ACF6AF603F

In case you have an IIS web application for your deployer application (HTTP upload), you can use the deployer-install.ps1 PowerShell script from DXA 1.1 to deploy the Search Module's indexer:

    '.\deployer-install.ps1' -deployerRootFolder "c:\inetpub\wwwroot\mysite" -indexerUrl "<Your AWS CloudSearch Search endpoint URL>" -searchIndexerType CloudSearch

Otherwise, use the procedure as described in the DXA 1.1 documentation here http://docs.sdl.com/LiveContent/content/en-US/SDL%20DXA-v2/GUID-1E2815A9-E5FF-4860-8D3A-95AE8CC3656D.
