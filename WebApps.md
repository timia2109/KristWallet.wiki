# WebApps
# -> UPCOMMING IN VERSION 1.1 <-
A WebApp is a normal website into the app. But it has more options as the Browser.
It has the KristAndroid API which explaned on this page.

## The KristAndroid JS API
v 1.1 JS functions:
 - **KristAndroid.sendKrist(String address | JSONString data)** : *void*
 - **KristAndroid.getAddresses()** : *JSONString*
 - **KristAndroid.getVersion()** : *number* 

### KristAndroid.sendKrist(String address | JSONString data) : void
Opens an Alert which allows the user to send Krists to your address. It's a void because it's handled async.
When window.onSendKST exists, it will be called after the user send or cancel.

If the parameter starts with '{' it will handled as JSON, else as an address.
JSON fields: ( [...] is optional)

|Field|Type|Description|
|---|---|---|
|address|string|The address where you want to send the KSTs|
|[amount]|number|Suggestion or number of Krists|
|[canEdit]|boolean|If you set an amount, you can disable, that the user can change that. But he will always askes if he want to send|
|[metadata]|string|The metadata of the transaction (part of KristAPI)|

Example:
```JavaScript
//Just donate to the address
KristAndroid.sendKrist("k840a8mqze");

//Or for buying or something
KristAndroid.sendKrist(JSON.stringify(
{
    address: "k840a8mqze",
    amount: 21,
    canEdit: false,
    metadata: "Hello from testside :)"
}));

// After request method
// sended : boolean
// address : String (the sender address)
window.onSendKST = function(sended, address) {
    if (sended) {
        //Yay! You have new KSTs
    }
    else {
        //Ohhh User cancel :(
    }
}
```

### KristAndroid.getAddresses() : JSONString
Returns a JSONString of an Array, with the registred addresses
Example:
```JSON
["k840a8mqze","k..."]
```

### KristAndroid.getVersion() : number
It returns the version code of the App or -1 if the request failed by Android (never happen)

**NOTE: The Version Code is a number (3), the App Version is a String ("1.1")**