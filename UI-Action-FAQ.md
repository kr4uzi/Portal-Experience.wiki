**Q**: How can I make a UI Action with Client Side Scripts (Client = true) work in the Service Portal?\
**A**: The Service Now Form Widget does not load UI Actions with Client = true in the Service Portal. You need to create two separate UI Actions if client side scripting is required for both Service Portal and Classic UI.

**Q**: I only need very basic Client Side Scripts for the Service Portal and I do not want to install a seperate application, what can I do?\
**A**: The easiest and probably most upgrade safe solution is to use a onSubmit Client Script which runs on both 'Desktop' as well as 'Mobile / Service Portal':\
```javascript
function onSubmit() {
  var actionName = g_form.getActionName();
  if (actionName != 'my_ui_action_name') {
    return;
  }

  var submitStatus = g_form.my_ui_action_status;
  if (submitStatus == 'pending') {
    return false;
  } else if (submitStatus == 'ok') {
    return true;
  }

  g_form.my_ui_action_status = 'pending';
  if (typeof g_modal !== 'undefined') {
    g_modal.confirm('Confirm Delete', 'Are you sure you want to delete this record?', function (confirmed) {
      if (confirmed) {
        g_form.my_ui_action_status = 'ok';
        g_form.submit(actionName);
      } else {
        delete g_form.my_ui_action_status;
      }
    });
  } else {
    var gm = new GlideModal('glide_confirm_standard');
    gm.setTitle('Confirm Delete');
    gm.setPreference('title', 'Are you sure you want to delete this record?');
    gm.setPreference('warning', 'true');
    gm.setPreference('onPromptComplete', function () {
      g_form.my_ui_action_status = 'ok';
      g_form.submit(actionName);
    });
    gm.on('closeconfirm', function () {
      if (g_form.my_ui_action_status != 'ok') {
        delete g_form.my_ui_action_status;
      }
    });
    gm.render();
  }

  return false;
}
```
Note: this method only works if all mandatory fields are already filled in.

**Q**: I have two separate UI Actions for Classic UI and Service Portal, but the Service Portal UI Action is now visible in the Classic UI. How can I make it so it is only visible in the Service Portal?.\
**A**: Add this to the condition string for the Service Portal UI Action:
```javascript
gs.action.getGlideURI().toString().startsWith('api/now/sp')
```

**Q**: I am trying to get started to create Client Side scripts for the Portal UI Action, but I don't know where to start?\
**A**: There are several example scripts (GlideAjax, Prompts, Confirm, ...) available as [templates](https://www.servicenow.com/docs/csh?topicname=template-bar.html&version=latest) to get you started.

**Q**: How can I override the green "Save" button on the widget form?\
**A**: Create a UI Action with action_name=sysverb_update