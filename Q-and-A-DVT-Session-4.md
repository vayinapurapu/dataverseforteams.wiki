## Q1) Can the BOT query external data source? 
   The answer is No. But you have the option of your FLOW inside the PVA connect to external data sources. But based on data source, you may be entitled to premium licensing.     

## Q2) Are the trigger phrases case sensitive?
    No they are not case sensitive. 

## Q3) Can we have the responses formatted which are coming from the PVA BOT?
    There are only limited options using 'markdown' language. Please refer to this link https://docs.microsoft.com/en-us/power-automate/approvals-markdown-support. Adaptive Cards are in roadmap and expected to come in this September 2021.

## Q4) Are Emojis supported in PVA BOTs?
    Yes Emojis are supported in Power Platform in responses, in naming and in comments. 

## Q5) Are all the actions shown in this demo to build the custom PVA BOT done using standard connectors? 
	Actions are tied to connectors not licenses. In this demo this PVA BOT is interacting with Data Verse for Teams, and the PVA is also residing inside teams. As long as you are interacting with standard connectors this is free of cost. But please note that this has 2 GB capacity limitation to the environment created for the team. 

## Q6) Can i change the display name of the BOT? 
    Yes you can change the display name. There is an option avaialble in upper right hand side. 

## Q7) How can i restart the submission? In other words is it possible to erase the current conversation and start all over?
    While testing the bot yes you can restart the conversation. After the BOT is installed to a team, there is no option of restarting the conversation. 

## Q8) Can i share the BOT outside the team members?
    The BOT you have created is residing inside the team. You can still export and import and share with your collegues (same organization) but not with external users. 

## Q9) can PVAs be used inside Power Apps or Power BI? 
    For the PVA inside teams, the answer is No. For the full version of PVA yes you can do, but involves some efforts to make it inline within the Power BI and Power App canvasses. 

## Q10) Does the PVA created inside teams have Owner, Member and Reader permissions? 
    A team owner or member can create BOTs and install them to the teams. Everybody else using / interacting with PVA BOT are readers. 

## Q11) Can you embed video inside chatbot? 
    As of this document, this is not possible. But there are updates coming in next quarter and may be there is a possibility. 

## Q12) How does PVA different from Azure Chat Bots? 
    Power Virtual Agent is low code way of designing chat bots and are end user and power user friendly. Azure BOT Services is complete customization framework which are developer friendly. Please refer to first 30 minutes of this video https://www.youtube.com/watch?v=5uNKnTJytsU to get more insights. 

## Q13) Is there a limitation on no. of API calls? 
   The PVA inside the flow has limitation of 15000 API run in 24 hour period which is huge. BOT actions are not counted towards this api runs. 

## Q14) Are there any issues BOTs pointing to multiple SPO lists? 
   There should not be any issues. 

## Q15) How can a BOT be published in Facebook, Personal web sites? 
   With the full version of PVA you can publish to Facebook and personal web sites. Please note that you can sign up for trial which will be active for 60 days and after that it is entitled to subscription charges. 

## Q16) When triggering the BOT, what connections are used to trigger the flow? 
   Connections still work the same way using the credentials selected. It still runs under the users context. 

## Q17) Can i use SPO list as data source to query and get response? 
   Yes, you can use SPO list as your backend data source. 

## Q18) Can we have html tables responses from PVA BOT? 
   Yes. you can use markdown language to achieve this.     