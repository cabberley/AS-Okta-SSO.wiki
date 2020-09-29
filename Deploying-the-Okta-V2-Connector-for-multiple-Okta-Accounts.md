The Okta Connector can be configured to Retrieve records from multiple Okta Accounts.

Perform an initial normal Deployment the Okta connector, to create the Azure Function and Code. Validate that it is configured and functioning correctly. By default the Azure Function adds an additional column to your data for ingestion called 'domain' which will add your unique part of the Okta FQDN for your account.

# To create a second Okta configuration 

1. Create a new Timer trigger Function with a unique name
2. Set the timer to trigger the function as per your requirements, (to set it to once every 10 minutes)
4. Copy the Run.ps1 code from the original function to your new function run.ps1
5. In the new Run.ps1 code make the following edits

    *  Find $ConfigName = "Okta1" and change the value to "Okta2"

    *  Find $apiToken = $env:apiToken and change the value to '$env:apiToken2'

    *  Find $uri = $env:uri and change the value to '$env:uri2'

6. Save your changes
7. On the main Azure Function Blade on the Azure Portal navigate to the 'Configuration' section under settings
8. In the Application Settings section Add the following new 'New application setting'
  
    *  Name: "apiToken2" value: <your second Okta Account API Token value>

    *  Name: "uri2" value:  "https://<Your Okta host name>.okta.com/api/v1/logs?since="

9. PowerShell is by default not a concurrency\parallel language on Azure Functions, to enable multiple executions to occur in parallel consider setting the following application settings as well. Please read the documents [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell?tabs=portal#concurrency) to understand the appropriate value for your implementation.

    *  Name: "PSWorkerInProcConcurrencyUpperBound" Value:

    *  Name: "FUNCTIONS_WORKER_PROCESS_COUNT" Value:

10. This should complete configuration and setup for a second Okta domain. If you require more than 2 just repeat the process and use unique names for each instantiation.
  