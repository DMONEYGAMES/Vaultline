# Vaultline 1.3.0 release test plan

Use synthetic/test credentials only. Do not use real payment card details or important passwords during pre-release testing.

## Build and install

- [ ] Desktop app, native helper ping, extension manifest, and UI version labels report 1.3.0.
- [ ] `node Tests/password-generator.test.js` passes.

- [ ] `Scripts/verify-static.sh` passes.
- [ ] `Scripts/build-macos.sh` builds on macOS 13+.
- [ ] Chrome extension loads without errors.
- [ ] Native Messaging host installs and reconnects after browser restart.
- [ ] Extension `ping` displays desktop connection status.

## Vault records

- [ ] Add, view, reveal, copy, edit, favorite, tag, and delete a login.
- [ ] Save two different usernames for the same hostname; confirm both appear.
- [ ] Confirm a login is only offered on its exact hostname; test a lookalike hostname and a subdomain.
- [ ] Change a password and verify the prior password is placed in history.
- [ ] Add/edit/delete a secure note.
- [ ] Add/edit/delete a personal identity and test the supported form fields.
- [ ] Add/edit/delete a synthetic Luhn-valid test card; test masked/reveal/copy controls.
- [ ] Confirm CVV/CVC and PIN are never requested or stored.
- [ ] Test tags, favorites, search, recently used, and configurable sidebar.
- [ ] Confirm card tags survive reload, edit, backup, and restore.

## Browser behavior

- [ ] Smart login suggestions prioritize the exact matching host.
- [ ] Save-password prompt appears only after a password field is filled and requires a deliberate click to save.
- [ ] Login autofill is user-triggered and never submits the form.
- [ ] Card autofill works only on HTTPS and never fills a CVV field.
- [ ] Password Generator Studio produces 12–64-character passwords and includes every selected character class.
- [ ] Excluding ambiguous characters removes I, l, 1, O, and 0; disabling every character class is rejected.
- [ ] Passphrase generation supports 4–10 words and each listed separator.
- [ ] Copy uses the configured clipboard-clear behavior; using a generated value places it in the login form without saving until Save is clicked.
- [ ] Keyboard shortcuts work and can be changed in browser shortcut settings.

## Security and recovery

- [ ] Unlock once, then reveal and copy several different login passwords and card numbers; confirm no additional macOS prompt appears during the five-minute desktop session.
- [ ] After five minutes, confirm the next protected reveal/copy action requests authentication again.
- [ ] Locking the desktop invalidates its cached authentication context; the next protected action requires a new unlock.
- [ ] Locking the browser extension invalidates the native-helper session; the next protected extension request requires authentication.
- [ ] Canceling macOS authentication cancels the requested operation.
- [ ] Clipboard auto-clear does not clear unrelated clipboard content copied later by another app.
- [ ] Create an encrypted `.vaultline` backup with a strong unique passphrase.
- [ ] Restore the backup into a clean test vault and compare record counts and content.
- [ ] Wrong backup passphrase is rejected; damaged backup is rejected.
- [ ] Security Center short/common/patterned/reused/stale/HTTP counts match synthetic test data and each affected entry shows its finding reason.
- [ ] Security Center findings contain no password or card-number values; selecting Review opens the associated login.
- [ ] UI clearly states no breach lookup is done.
- [ ] Activity history records expected operations without storing secret values.
- [ ] Inspect browser and native logs to ensure passwords/card numbers are not logged.

## Release gate

Do not describe Vaultline as production-ready or audited until these tests pass on supported Macs/browsers and an independent security review has been completed. Record platform versions, test dates, and failures in the release notes.
