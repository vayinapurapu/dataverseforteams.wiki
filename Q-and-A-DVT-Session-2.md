## I am unable to see the option for creating PowerApps for Teams? what can I do?
It could be because your Tenant Admin have blocked the PowerApps for Teams at the admin center. You have 2 options.
To create a developer tenant, where you have a complete functionality of O365 Tenant, and have full power in managing the tenant. You can create the Power App inside teams. You can go here to set up your dev tenant. 
Also Inside your tenant, if you want to take advantage of premium features, then there is PowerApps community plan. This is again a free plan for individuals. it is only to experiment and see how the premium action works. You can sign up for community plan by clicking here. You can also find more information about community plan by clicking here. You will get whole power platform spectrum including Data Verse for free. Again this is just to try out. You cannot create any production grade apps using community plan. 
## Do I need the same level of permissions as then I am building a Data Verse table from within PowerApps? 
As long as a you are member or owner of teams, you can create a Table in Data Verse for teams. 
## I cannot see the full options of the columns for instances while clicking on ‘Autonumber’ advanced properties? 
Please note that the apps that are designed within Teams interphase or not responsive. Kindly tree moving to bigger screen and you should be good. 
## What if I do not have a bigger screen? 
unfortunately you need to have minimum of 27’ screen to get best design experience. 
## Can you change the type of Primary column name? 
No you cannot change the type. However you can create additional columns in Data Verse and make it primary. (Needs correction here)
## Can I use dynamic text as prefix?
not currently. I believe you can only keep number prefix (Need correction here)
## Do we know how exactly the data is stored behind the Data Verse?
 MSFT Data Verse is beefed up in the cloud, its all azure. It is using multiple Azure services, to create Data experience for end users. It is SQL at backend. 
## Is there a limitation on No. of tables?
There is no limitation of No. of tables you create inside a dataverse. However as part of standard user licenses, there is only 2GB space allocated to Data Verse for teams that is created for that particular Team. If you want more space then you have an option to transfer the data to ‘Data Verse’ which requires a premium license. Also note that the limit is not per app per team. The database limit is 2 GB. 
## Is there a way to change the format of Date? 
There is Text Formula in Power Apps and you can do it easily. Please follow the link to official MSFT documentation. 
## What is the programming language used in Power Apps?
It is called PowerFx. This is excel like in nature. 
## Can I have simply Canvas App Embedded in Teams? 
If you want to use Data Verse as backend data source, in that case you want to pay for premium license cost. You can start with Data Verse teams to check for small scale of users and scale it based on usage. Also Data Verse for teams comes a free with all the features. Only limitation is the hard limit on size which is 2 GB. 
## Can we have a field required, based on a condition? In other words, can we have dynamic mandate fields?
Yes. you can do it. Watch the video at 56:12 seconds in this video training. 
## Can we have custom alert in Pop Up screen for validation?
Yes. you can use, Notify in PowerApps. You can check validation video here. 
## Can we share the app also in a private channel?
No. You can only share an app to public channels. The reason is the architecture of private channel is a little different. it creates a separate SharePoint site, the permissions are different. 
## Can we publish to all the users in organization? 
Power Apps for teams using Data Verse for Teams, is meant for single team. You cannot publish to all users in Organization. However, You can have share with collegues feature, where you can grant permissions to your app, using an AD security Group, where in you can add up to 10,000 users. You can also share the template of the app to other users and they can start utilizing it. 
## What license is required to create an app using PowerApps in Teams?
At first they need to have valid M365 licenses which comes with M365 subscription (E1,E3,E5 etc) and User should have an permission to access teams. As long as user is a Member or Owner, and assuming the Tenant admin did not block the PowerApps, an users should be able to create a PowerApp inside Teams. 
## Can I use different data source for example SharePoint and create this Help Desk App?
Yes you can do that. It has little additional work. SahrePoint permissions act differently. you need to set up row level permissions, and SharePoint performance degrades after 2000 records. you can also do this in SQL. 
## Can I app look visually appealing? 
yes, you can do that. you can follow couple of references
[Here](https://www.youtube.com/watch?v=jvhhw-03Oks) April talks some tips,
[Here](https://www.youtube.com/watch?v=bnC8u3gdWss) Reza talks about Gallery Idea,
[Here](https://www.youtube.com/watch?v=YP1mrEv0YZY) Deepak talks about accordions in gallery,
[Here](https://techcommunity.microsoft.com/t5/microsoft-365-pnp-blog/how-to-beautify-your-power-apps/ba-p/2280799) the blog gives you ideas,
[Here](https://pnp.github.io/powerplatform-samples/samples/powerapps/) you can look into some of the beautiful apps developed by community. 
## Are the Apps designed now are avaialble in mobile App?
Kindly note that, the Power App apps designed inside Teams Interphase, are not available in ‘PowerApps’ mobile app. These are only available in ‘Teams’ mobile app. 
## Is there a way to prevent team members from modifying table structure? 
Here is how the permission works. As a owner, you can revoke the access to the members, so that members can only create and modify their own records, or you can give them access to only view the items. However, there is a bug in the system, as of this document, as a member you have access to Data Schema and you can modify or delete it. MSFT PG is actively working in this bug. 
## Do we have to use components in Power Apps for teams?
Do not use local components as they are deprecated inside Data Verse for Teams.
## Can I use OnPrem Gateway to link up data to Data Verse for teams to overcome 2 GB limit? 
No you cannot do that. Data Verse for Teams is only for teams and it is hosted in cloud. The environments gets created for that team and there is 2 GB limit. 
## Is there a way to migrate your Canvas App to Data Verse for Teams? 
Export and import options are available. you can use them to migrate your apps from one Enviornment to another. You can go [here](https://powerapps.microsoft.com/en-us/blog/powerapps-packaging/) for details. 
