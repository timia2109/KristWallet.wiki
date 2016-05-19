KristPay (V. 1.3)
===
![KristPay](http://i.imgur.com/U5romqw.png)

KristPay is a QR Code Reader, which allows users to simply scan data for your transactions.
Simply create a String QR Code with the following syntax:

```
kst;address;amount;canEdit;metadata
```

Example:

```
kst;k840a8mqze;1;0;Cool metadata :D
```

Syntax:

|Arg Number|Description|Possible Values|
|---|---|---|
|1|Must be kst else it would not parsed|"kst"|
|2|The receiver address|"k....."|
|3|The number of KSTs to send|1,2,...|
|4|Do you allow the user to edit the amount/metadata?|0=false, all other values true|
|5|Metadata for the transaction|String|
