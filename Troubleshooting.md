### AutoGreet is not greeting anyone

Check:

1. An active venue is selected.
2. **Auto-greet enabled** is turned on.
3. The visitor is not blacklisted.
4. The visitor is in the correct detection or greeting region.
5. The correct macro is selected for their greeting category.
6. The macro is enabled.
7. The **Log** tab has no syntax errors.

### My macro stopped the queue

Open the **Log** tab. Unsupported macro syntax tries to pauses AutoGreet so it does not keep sending broken commands. Fix the macro, then turn AutoGreet back on.

### Someone was already inside when I arrived

Visitors already present when you arrive are marked as already present so AutoGreet does not accidentally greet a full room. Use **Manual Scan** if you intentionally want to greet everyone currently there.

### Emotes fail because the player is not loaded

Enable:

```text
Settings > General > Greeting behavior > Queue targeted emotes until targetable
```

### Returning visitors are not being re-greeted

Make sure:

1. **Greeting timer for returning visitors** is enabled.
2. The visitor was actually greeted before.
3. The selected time has passed since their last main greeting.
4. The visitor left and re-entered.
5. They are not skipped, blacklisted, or already in the ungreeted list.