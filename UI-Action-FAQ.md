Q: How can I make a UI Action with Client Side Scripts (Client = true) work in the Service Portal?\
A: The Service Now Form Widget does not load UI Actions with Client = true in the Service Portal. You need to create two separate UI Actions if client side scripting is required for both Service Portal and Classic UI.

Q: I have two separate UI Actions for Classic UI and Service Portal, but the Service Portal UI Action is now visible in the Classic UI. How can I make it so it is only visible in the Service Portal?.\
A: Add this to the condition string for the Service Portal UI Action:
```javascript
gs.action.getGlideURI().toString().startsWith('api/now/sp')
```

Q: I am trying to get started to create Client Side scripts for the Portal UI Action, but I don't know where to start?\
A: There are several example scripts (GlideAjax, Prompts, Confirm, ...) available as [templates](https://www.servicenow.com/docs/csh?topicname=template-bar.html&version=latest) to get you started.

Q: How can I override the green "Save" button on the widget form?\
A: Create a UI Action with action_name=sysverb_update