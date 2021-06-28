### How can I create Power Apps in Teams? 
-	For creating the apps for teams, you need to go to Power Apps interface inside teams. the power apps maker portal (https://maker.powerapps.com) will not have no relation in this context. 

### What is the difference between Dataverse and Dataverse for Teams (DVT)
-	Dataverse for teams comes free with standard M365 subscription with 2 GB and 1 M records limitation, whereas Dataverse comes with premium license
-	There is a limit on no of environments you create. For every 20 M365 licenses you can create 1 environment for free. 
### What if I use Premium connector for PowerApps created inside Teams? 
-	you need to have premium licenses for all the users interacting with App
### What if I use Custom connector for PowerApps created inside Teams? 
-	If you developed an API in Azure, using APIM (API Management) and your are deploying inside you Microsoft Teams, and this is also called building custom connector and if your application interacts with this custom connector, you do not require premium license. You still need to pay for Azure cost. 
### Is there a limit on api runs consumed by Power Virtual Agents? If so what are limitations? 
-	If you have an App inside the teams, and it has configured with PVA (Power Virtual Agent) there is an api limit for PVA interacting with your App which is 15000 API calls per day which is more powerful. There is no limit on no. of PVAs you create for your App. 
### How can I overcome 2 GB storage limitation is there any directions?
-	There is no way to overcome the 2 GB and 1 Million storage limits. If you upgrade your App inside teams, each user using this app should have premium license to use it. 
### Is there any way to share the App outside the Teams? 
-	You can share the app inside the teams to outside colleagues only who are part of your organization and you can do it by creating only one AD security group and that group has limit of 1000 users. By default the app inside the teams will be shared with OMG (Owners, Members and Guests)
### What is the connection between capacity, licensing in Power Platform? 
-	Environments requires capacity not licensing. Licensing adds to capacity. If you have an standard M365 subscriptions (E1, E3 E5 etc), for each 20 licenses you can create 1 environment for free. you need to have minimum 2 GB storage capacity free to spin up the environment. you can buy additional capacity. Please refer to this link for more information. Please note that Microsoft Dataverse capacity (database, file, log, and add-ons) is pooled across the tenant and shared among all environments and workloads.  
### Can I make my PowerApps inside teams, Canvas and Model driven offline? 
-	No you cannot make PowerApps inside teams offline. You can do Model Driven App fully offline, you can do for Canvas App partially offline, it requires additional work. 
### How can I better manage environments for my organization that are created as part of Dataverse for Teams? 
-	It is better to put governance. Each user can create a Power App inside teams. The better use case would be create an additional power app, which requests for Power App inside teams, and a flow gets triggered to start an approval process, once the manager and Teams admin approves an environment is created and you will be added as an owner. 
### Are the Apps created by Power Apps inside teams are responsive? 
-	By default the apps that are created inside the teams Power Apps context are not responsive, you can make it responsive but you need to do it via containers. you can refer more on responsive design by going through the below YouTube links. 
a)	https://www.youtube.com/watch?v=HIS36rspx6g&t=37s – talks about responsive design for canvas apps.
b)	https://www.youtube.com/watch?v=bND8yN4jng0&t=140s – talks about responsive design using containers and templates. 
### What happens to guest users if my app gets upgraded to premium license?
The guest users should have premium license to use it. They can get premium licenses assigned from their source tenant, or they can get one assigned in your tenant. 