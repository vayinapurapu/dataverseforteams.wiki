## Q1) Is there a row level security available in Data Verse for Teams? 
    The answer is partial yes. Below are the permissions available in Data verse for teams.      
* Private: only see their own content . Technically this is row level.
* Collaborator: Users can see all the records, but can only modify their content
     If you want to have a specific record level, for instance i want to have record with category HR, to be avaialble to only a person or Group, that is not available for DVT. It is available in full version of Data Verse.

## Q2) How many maximum flows runs allowed for E3 license type. 
    it is not tied to flow runs. It is API call per day. it consumes 2000 API runs for 24 hour time period. No longer no. of flow runs. 

## Q3) Can we use 'Ask in PowerApps' in Teams Flow?
    Yes, you can build that. There are parameters you can pass from the power apps to teams flow. 

## Q4) How can we know the data residency of the App while using Data verse in Teams, as for some compliance restrictions, is Multi Geo enabled for PowerApps in Teams?
    Data residency in Teams: the environments gets created in your region. Data verse environments behaves same. There are no multi-geo environments as of now.  

## Q5) Is it possible multiple approval in Adaptive Cards?
 I can pass adaptive cards to multiple users, where in i can send the adaptive card to multiple users and get the responses, a group approval in other words.In serial approval, there is no People Picker in Adaptive cards, you can still use simple text and then enter the user email and pass the card to user, but     you are not having the resolving user to correct email addresses where 'People Picker' has. 

## Q6) Is it possible to have conditional logic (visibility) in Adaptive Cards?
    Not at this point. The version for adaptive cards associated with Teams is 1.2. The only version Teams support as of now. The conditional visibility (Showing and hiding fields) came in later versions of 1.2. Once Teams support later versions, then it can have conditional visibility. 

## Q7) Is it possible to make a field mandatory in adaptive card in Teams?
    The answer is no. The teams currently support version 1.2 which do not have conditional logic. Once teams start supporting the latest Adaptive Cards version then you can have mandatory fields. 

## Q8) Can i brand 'Send an Email with Options' action in Power Automate?
    No. You need to use as is. There is no customization available. 

## Q9) Do you recommend on creating UI by using Adaptive cards or creating UI components using Teams? 
    Yes. You can design the UI elements based on need. When going to Power Apps you might have to do more configuration and customization have little more work. 
    Whereas Adaptive Card UI in teams is simplified, where it is declarative, you can drag and drop the components it gets the resultant JSON template for you to use directly in Power Automate Flows. 

## Q10) Can we have Auto Assignment of document approvals? 
Yes. you can do assignment approvals to documents in document libraries based on their metadata. Check out this video https://www.youtube.com/watch?v=NZeJB4dGCq0&t=42s for step by step implementation. 

## Q11) Can i have Adaptive cards sent to On-Prem version of Outlook?
 There might be a possible ways to send Adaptive cards to On-Premises outlook. It requires premium connectors and formatting html and how the authentications set up in your tenant. 

## Q12) What are different ways to reach users for Approvals in PowerAutomate?
 You can reach out to user in different ways. Whenever an approval is assigned to an user he gets notified on following ways. 
1. Outlook / Email: The classic way where the user is notified and he can act in emails using approval cards, without going outside the context.
1. Teams Approval App: If the user is Teams client / Teams app, and then user gets notified from the teams application, where in the task can be responded.
1. Flow Mobile App: Users will also be notified via flow mobile app, where in task can be responded from mobile.
1. Flow Web Site: Users will also have the dashboard of pending approvals from https://flow.microsoft.com web site.

## Q13) If i need the full feature of Data verse, and also need to have a MSFT teams specific app, do i just develop using the stand-alone version of Power Apps and add that app to MS Teams as a Tab? 
Yes. There are steps involved.
•	step1: Go to make.powerapps.com and build your app connected to any data sources available. 
•	step2: If you want to bring it to teams? you have an option to generate a Teams package once you go      to your App details.
•	step3: The package has to be uploaded to the Teams and uploaded to App center in Teams. Your teams admin has to approve, in order to make it available to all users in org. 

## Q14) I have an attendance tracking app, users will have to scan a QR code to sign-in. On scan, it captures their details, lat, and long. The lat and long are often Off or come from cache? 
     Device location services needs to be turned On. 

## Q15) Is there any simple way to segregate item creator and approver permissions, to prevent the creators self-approving? 
 It depends. If SharePoint as a backend, in PowerAutomate, there is permission action which can be used to break the permissions based on status. You can also use http action to break the permissions of the item, giving the creator read access and approver 'Write Access' during the approval in progress. Checkout this  article from Microsoft Docs. https://docs.microsoft.com/en-us/sharepoint/dev/business-apps/power-automate/guidance/manage-list-item-file-permissions. 

## Q16) How can we create task form approval process. Like we used to do with SharePoint designer workflow?
Inside teams, forms for approvals, Power Automate doesn't have the feature. It cannot be customized. you can design the forms in Power Apps, and make them fill out you can use Adaptive Cards more like a task form. There are options. There are no task forms for PowerAutomate approvals but there are workarounds. 

## Q17) What is the Power BI developer can get from Teams? 
 There are some options to integrate. Please check out these videos 
•	This video,https://www.youtube.com/watch?v=jk6Oy2pYKj4  talks about latest 'Power BI app in Teams'. 
•	This video https://www.youtube.com/watch?v=xA15y1ja6rw talks about viewing, subscripting reports in Teams. Viewing and sharing reports, spotlighting reports is possible in Teams. The development of reports needs to be done in Power BI and should be published in workspaces.           

## Q18) Is there any way to migrate SharePoint Designer Workflow to new Power Automate Platform?
There is no way as of now. Focus on Power platform to enhance the existing experience. The only way is to recreate step by step. 

## Q19) Is there a version history in tables stored in DVT? Like you can have in SharePoint? 
 Not at this point.

## Q20) Do you know anything about interacting with Breakout Rooms in Teams? 
 As of this document, there are not many options available to interact remotely with MSFT Teams breakout rooms using PowerAutomate. There could be features coming down the line. 
     
