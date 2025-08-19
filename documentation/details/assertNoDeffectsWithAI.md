---
description: >-
  Detect UI defects like clipped text or overlaps using experimental AI in
  Maestro and generate reports.
---

# assertNoDefectsWithAi

{% hint style="warning" %}
This is an **experimental** feature powered by LLM technology. All feedback is welcome.
{% endhint %}

```yaml
- assertNoDefectsWithAI
```

Takes a screenshot, uploads it to an LLM with a pre-made prompt, and asks the model if it sees any common defects in the provided screenshot.

Common defects include text and UI elements being cut off, overlapping, or not being centered within their containers.

### When to use?

We hope for `assertNoDefectsWithAI` to be used as a "smoke test" for parts of your app that you want to ensure that "look right".

### Output

Output is generated in HTML and JSON formats in the folder for the individual test run:

```
~/.maestro
└── tests
    ├── 2024-08-20_213616
    │   ├── ai-(My first flow).json
    │   ├── ai-(My second flow).json
    │   ├── ai-report-(My first flow).html
    │   ├── ai-report-(My second flow).html
```

<figure><img src="https://2384395183-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fn5KVIOjVkVjYRyVWZ0yT%2Fuploads%2Fgit-blob-c2909fc1a2e650255b19d003fb4aa19d0f25f02c%2Fai_demo.png?alt=media" alt=""><figcaption></figcaption></figure>

### Configuration

{% content-ref url="../configuration/ai-configuration" %}
[ai-configuration](../configuration/ai-configuration)
{% endcontent-ref %}
