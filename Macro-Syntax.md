AutoGreet supports a limited, safe macro syntax. See Help tab in AutoGreet settings for full list of supported syntax and emotes.

Supported examples:

```text
/dote <t>
/tell <t> Welcome to the venue!
/wait 1
/tell <t> Feel free to ask staff if you need anything!
```

You can also use:

```text
/tell <playername> Welcome to the venue!
/t <playername> Welcome back!
/wave
/hug <t>
/hum
/beesknees
<wait.1>
```

`<playername>` is replaced with the visitor’s `First Last@World`. This is useful when targeting is not possible.

Example macro:

```text
/dote <t>
/wait 1
/tell <t> Welcome to the venue!
<wait.1>
/tell <t> Enjoy your stay!
```

If a macro has unsupported syntax, AutoGreet tries to pause the queue and shows the issue in the **Log** tab.