This page documents examples of tests on how to reproduce/fix a *weechat* script developed on this repo.

## Testing colorize_nicks.py (version 33) meta-chars bug

### Description

Nicks that contain regex meta-chars (e.g. `^`, `$`, `|`, `-`) are not colorized but only when they are escaped (e.g. `\-`, `\|`), thus re-escaped incorrectly.

This was fixed in https://github.com/ryoskzypu/weechat_scripts/commit/714c2f1982497af80c5f10721bc211fa60d3359d.

### References

Lore on Libera.Chat

<img width="765" height="414" alt="image" src="https://github.com/user-attachments/assets/02245796-32ca-4e2d-b3d2-406ba7b83d45" />

(Notice `\-` nick in nicklist)

### Note

At least 2 *weechat* instances must be opened for this: one to send messages and the other with devel script loaded (to check nick colors).

### Test bug

1. Open the first instance and create a test channel

    ```sh
    weechat --no-connect --no-script

    # Assume 'libera' server + avoid auto-joining channels.
    /connect libera -nojoin

    /j ##testing-weechat
    ```

1. Replace old script with devel version

    ```sh
    cd ~/.local/share/weechat/python
    mv colorize_nicks.py colorize_nicks_33.py
    curl -LO https://raw.githubusercontent.com/ryoskzypu/weechat_scripts/refs/heads/main/python/colorize_nicks.py
    ```

1. Open the second instance and load old script

    ```sh
    weechat --no-connect --no-script
    /script load colorize_nicks_33.py
    /connect libera -nojoin
    ```

1. Create the `\-` nick from second instance

    ```sh
    /j ##testing-weechat

    # NOTE: The color of created nick in nicklist is irrelevant.
    /perl eval weechat::nicklist_add_nick(weechat::current_buffer(), '', '\-', '', '', '', 1)
    ```

1. Send test messages in the channel from first instance

    ```
    Sup \- ?
    keanu reves - "yah"
    ```

### Test fix

1. Load devel script

    ```sh
    /script unload colorize_nicks
    /script load colorize_nicks.py
    ```

1. Rejoin the channel to colorize nicks

    ```sh
    /cycle
    ```

1. Recreate the nick from [Test bug](#test-bug) step 4, then resend messages from step 5

    `\-` nick should be colorized correctly and single hyphen left alone.

    <img width="617" height="356" alt="image" src="https://github.com/user-attachments/assets/ea9642b5-556f-42c7-be0f-e2682b4a21ff" />

    (SS taken on the same channel but using a recent *colorize_nicks.py*)