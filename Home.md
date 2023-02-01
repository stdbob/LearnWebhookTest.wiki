Welcome to the LearnWebhookTest wiki!

Gollum is the name of a GitHub event that is fired whenever a page in a repository's wiki is created or updated.


Setting | Value
-- | --
Payload URL | URL for your Azure function app from the previous exercise. For help see the following note.
Content type | From the dropdown list, select application/json.
Which events would you like to trigger this webhook? | Select Let me select individual events. In the event list that appears, scroll down and select the Wiki checkbox. Make sure no other checkboxes are selected.
Active | Checked.

```
module.exports = async function (context, req) {
    context.log('JavaScript HTTP trigger function processed a request.');

    const name = (req.query.name || (req.body && req.body.name));
    const responseMessage = name
        ? "Hello, " + name + ". This HTTP triggered function executed successfully."
        : "This HTTP triggered function executed successfully. Pass a name in the query string or in the request body for a personalized response.";

    if (req.body.pages[0].title){
        context.res = {
            body: "Page is " + req.body.pages[0].title + ", Action is " + req.body.pages[0].action + ", Event Type is " + req.headers['x-github-event']
        };
     }
     else {
        context.res = {
            status: 400,
            body: ("Invalid payload for Wiki event")
        };
    }
}
```
