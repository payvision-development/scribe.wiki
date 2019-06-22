Web Hooks provides a way to send a JSON representation of an event to any service, to start sending this events go to your VSTS project service hooks page and configure the VSTS event to fire it when any of this event types occurs:

- Release deployment started: `ms.vss-release.deployment-started-event`
- Release deployment approval pending: `ms.vss-release.deployment-approval-pending-event`
- Release deployment approval completed: `ms.vss-release.deployment-approval-completed-event`
- Release deployment completed: `ms.vss-release.deployment-completed-event`

Service Hook configuration:

- Service Hook URL: https://myhost/vss/release  
- Resource details to send: All 
- Messages to send: All 
- Detailed messages to send: All 

![VSTS Service Hook creation](https://raw.githubusercontent.com/payvision-development/scribe/master/img/service-hook-configuration.gif)

Create one service hook for each release deployment event:

<p align="center">
  <img src="https://raw.githubusercontent.com/payvision-development/scribe/master/img/service-hooks.png" alt="Service Hooks">
  <br>
</p>

For more information about how to configure VSTS service hooks events go to: https://docs.microsoft.com/en-us/vsts/service-hooks/services/webhooks?view=vsts

## Freshservice

Freshservice is a cloud-based service desk and IT service management (ITSM) solution. The above service hook configuration will result in a detailed and always updated Freshservice Change for each deployment, most of the descriptions constains links to each item in Azure DevOps / TFS portal.

<p align="center">
  <img src="https://raw.githubusercontent.com/payvision-development/scribe/master/img/freshservice-change.png" alt="Freshservice Change">
  <br>
</p>