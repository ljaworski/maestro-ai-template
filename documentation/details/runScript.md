# runScript

The `runScript` command runs a provided JavaScript file.

```yaml
appId: com.example
env:
    MY_NAME: John
---
- launchApp
- runScript: myScript.js
- inputText: ${output.myFlow}
```

A script would typically perform some action and set an output value that could be accessed later. See [outputs](../../advanced/javascript/outputs "mention") for more information.

```javascript
var uppercaseName = MY_NAME.toUpperCase()

output.myFlow = uppercaseName   // returns 'JOHN'
```

{% hint style="info" %}
You can directly access `env` parameters from within JavaScript. See [parameters-and-constants](../../advanced/parameters-and-constants "mention") for more information.
{% endhint %}

For more information regarding JavaScript, please refer to the JavaScript section:

{% content-ref url="../../advanced/javascript" %}
[javascript](../../advanced/javascript)
{% endcontent-ref %}

### File Paths

Paths can be relative or absolute. Relative paths are required for cloud running. Relative paths are relative to the calling flow, not to the directory running the command.

In a directory structure like this:

```
├── flows
│   └── test.yaml
└── scripts
    └── uppercase.js
```

The flow `test.yaml` would look like this:

```yaml
appId: com.example
env:
    MY_NAME: John
---
- launchApp
- runScript: ../scripts/uppercase.js
```

### Passing parameters

`runScript` accepts `env` parameters, in the same way as `runFlow` does (see [nested-flows](../../advanced/nested-flows "mention")).

```javascript
- runScript:
    file: script.js
    env:
       myParameter: 'Parameter'
```

### Running conditionally

You can use conditionals to run a JavaScript file when some condition is true. For more information, please refer to the [conditionals](../../advanced/conditions) documentation.

### Console logging&#x20;

Console logging is supported from the JavaScript files provided in `runScript` command. Logs from JavaScript are redirected to the console when using Maestro CLI.&#x20;

<figure><img src="https://2384395183-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fn5KVIOjVkVjYRyVWZ0yT%2Fuploads%2FNpeXQ4etPbfBS7IwxBb7%2Fimage.png?alt=media&#x26;token=eb30ecdb-c605-4837-a95a-9a9fa52d63a0" alt=""><figcaption></figcaption></figure>



{% hint style="warning" %}
Remember that when running in the cloud and requiring another file, you must specify a folder on the command line not just the flow file, e.g. `maestro cloud myApp.apk ./myTestsFolder` else Maestro won't have the files required to run your tests, and you'll receive a 'Failed to parse file' error.
{% endhint %}
