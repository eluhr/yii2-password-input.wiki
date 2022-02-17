An event will be triggered when the toggle visibility button is clicked

Example usage

```javascript
$("#password-input-1").on("toggleVisibility", function(event, data) {
  // data = {
  //    newVisibility: newVisibility, 
  //    oldVisibility: oldVisibility
  //}
  $("#password-input-2 + .input-group-btn > .password-input-toggle-button").trigger('click');
})
```