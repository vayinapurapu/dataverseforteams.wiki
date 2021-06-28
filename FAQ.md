### How can I create Power Apps in Teams (Dataverse for Teams)? 
-	For creating Power Apps for teams, you need to install the Power Apps App for Microsoft Teams and go to the Power Apps interface inside teams via the App. The power apps maker portal (https://maker.powerapps.com) will not be the location for building Dataverse for Teams based Apps. 

### What is the difference in licensing between Dataverse and Dataverse for Teams (DVT)
-	Dataverse for teams comes free with standard M365 subscription (Office licenses which includes Teams) with a database capacity limit of 2 GB or 1 M records per Team, whereas Dataverse requires the premium license.
-	There is a limit on number of environments you create in Dataverse for Teams. For every 20 M365 licenses you can create 1 Teams environment for free. 

### What if I use Premium connector for PowerApps created inside Teams? 
-	you need to have premium licenses for all the users interacting with App.

### What if I use Custom connector for PowerApps created inside Teams? 
-	If you developed an API in Azure, using APIM (API Management) and your are deploying inside you Microsoft Teams, and this is also called building custom connector and if your application interacts with this custom connector, you do not require premium license. You still need to pay for Azure cost. 

### Is there a limit on API runs consumed by Power Virtual Agents? If so what are limitations? 
-	If you have an App inside the teams, and it has configured with PVA (Power Virtual Agent) there is an api limit for PVA interacting with your App which is 15000 API calls per day which is more powerful. There is no limit on no. of PVAs you create for your App. 

### How can I overcome 2 GB storage limitation and not pay a premium license cost? is there any directions?
-	There is no way to overcome the 2 GB / 1 Million storage limit. If you upgrade your Dataverse for Teams environment to full Dataverse, each user using this app would need to have the premium license to use it. 
-       Alternatively, the maker can create a flow to move the data from the Dataverse Table to a different data source (SharePoint, Excel etc.) to archive the data.

### Is there any way to share the App outside the Teams? 
-	You can share the app with users outside of Teams. This is called as colleagues who are part of your organization and you can do it by creating a AD security group. The current limit for sharing with an SG was upped from 1000 to 10,000 and can be update beyond that using a PowerShell script. 
By default the app inside the teams will be shared with OMG (Owners, Members and Guests) users of the Team.

### What is the connection between capacity, licensing in Power Platform? 
-	Environments requires capacity not licensing. Licensing adds to capacity. If you have an standard M365 subscriptions (E1, E3 E5 etc), for each 20 licenses you can create 1 Teams environment for free. To create Power Platform environments, you need to have minimum 1 GB storage capacity free to spin up the environment. You can buy additional capacity. Please note that Microsoft Dataverse capacity (database, file, log, and add-ons) is pooled across the tenant and shared among all environments and workloads.  

### Can I make my PowerApps inside teams, Canvas and Model driven offline? 
-	Dataverse for Teams currently does not support Model Driven Apps. Model driven apps can be made fully offline, for Canvas App inside Teams there is no offline features. Standalone Canvas Apps can have offline features but offline data capacity is limited.

### How can I better manage environments for my organization that are created as part of Dataverse for Teams? 
-	It is best to put governance in place. Each user can create a Power App inside teams as long as they have a valid Teams license. The better use case would be create an additional power app, which requests for Power App inside teams, and a flow gets triggered to start an approval process, once the manager and Teams admin approves, a Teams environment for Dataverse is created and you will be added as an owner. 

### Are the Apps created by Power Apps inside teams responsive? 
-	By default the apps that are created inside the teams Power Apps context are not responsive, you can make it responsive but you need to do it via responsive container controls. you can refer more on responsive design by going through the below YouTube links. 
a)	https://www.youtube.com/watch?v=HIS36rspx6g&t=37s – talks about responsive design for canvas apps.
b)	https://www.youtube.com/watch?v=bND8yN4jng0&t=140s – talks about responsive design using containers and templates. 

### What happens to guest users if my app gets upgraded to premium license?
The guest users should have premium license to use it. They can get premium licenses assigned from their source tenant, or they can get one assigned in your tenant. 