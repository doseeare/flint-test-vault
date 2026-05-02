# Release Checklist

A lightweight checklist for shipping a Flint build.

## Before release

- [ ] Run unit tests
- [ ] Install debug APK on a device
- [ ] Connect the demo vault
- [ ] Verify public repositories work without a token
- [ ] Verify read-only vault actions are disabled
- [ ] Verify personal vault edit and push flow

## Notes

The demo vault should be safe to delete from the app, because users can always reconnect it from the public repository URL.

Related: [[Projects/Flint App Tour]], [[Notes/Wikilinks and Graph]]
