---
description: >-
  Open links or deep links in apps or browser with Maestro, bypassing iOS
  security.
---

# openLink

To open a link on a device (i.e. a deep link):

```yaml
- openLink: https://example.com
```

### Auto verification of your Android Apps&#x20;

If your app shows a disambiguation dialog along with other apps that can open the web link:

&#x20;![](https://2384395183-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fn5KVIOjVkVjYRyVWZ0yT%2Fuploads%2Fhnrm6Kic78tcdN0fyaiw%2Fapp-disambiguation_2x.png?alt=media\&token=90deb807-959d-44e8-87b9-9e354c848c9b)

You can auto-verify the web link to be opened by your app with `autoVerify` attribute:

```yaml
- openLink: 
    link: https://example.com
    autoVerify: true
```

Beyond Android version 12, web links are by default opened in the web browser. It is possible for maestro to also auto-accept agreements of Google chrome if shown with the same `autoVerify` flag.

### Opening web links in the browser for Android

It is possible with maestro to force open web links with the web browser:

```yaml
- openLink: 
    link: https://example.com
    browser: true
```



### Deeplinks and Custom Protocols

Maestro will also handle custom protocol links in the openLink command:

```
- openLink:
    link: awesomeapp://settings
```

#### iOS Security Confirmation Dialogs

On some iOS versions, the first time the app is launched via deeplink, the OS security may ask for user confirmation. Note that accepting this prompt is permanent for a Simulator, and not affected by things like clearing app state.&#x20;

<p align="center"><img src="https://2384395183-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fn5KVIOjVkVjYRyVWZ0yT%2Fuploads%2FhMEyD7TSwYxaLTjJlhRs%2Fimage.png?alt=media&#x26;token=c49169f7-5f6f-4f2a-a785-1cb19be7f4b9" alt=""></p>

You may need to cater for this in your flow. Example:

```
- openLink:
    link: awesomeapp://settings
- runFlow:
    when:
      visible: 'Open in "Awesome App"'
    commands:
      - tapOn: Open
```

