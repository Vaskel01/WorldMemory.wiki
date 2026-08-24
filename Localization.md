# Localization

Localization files live under:

```text
content/localization/
```

Bundled `en_us.yml` example:

```yaml
zone.pale_basin: "Pale Basin"
dialogue.collector.first_meeting.start: "The Ash remembers a shape before it remembers a name."
dialogue.common.continue: "Continue"
remnant.message.default: "Someone was here. The world did not forget."
```

Narrative defaults:

```yaml
narrative:
  default-locale: "en_us"
```

Dialogue nodes may use either direct `text:` or `text-key:`. Speaker/profile systems can also provide presentation metadata independently of the localized line.
