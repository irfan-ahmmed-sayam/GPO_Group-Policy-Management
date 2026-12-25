
# Reset Default Domain Policy Using DCGPOFix | Group Policy Management

## Overview

In this practical lab, I demonstrated how to reset the **Default Domain Policy** to its original default configuration using the `DCGPOFix` command-line tool.

To test the reset process, I randomly selected and enabled a few policies within the Default Domain Policy. After that, I used the DCGPOFix command to restore the policy to its default state.

## Tasks Performed

- Edited and enabled a few settings within the Default Domain Policy.
- Used the DCGPOFix command to reset the Default Domain Policy.
- Restored the policy to its default configuration.
- Verified that the previously enabled policies returned to the **Not Configured** state.

## Command Used

```cmd
dcgpofix /ignoreschema /target:domain
```

**Command Description:**
- `/ignoreschema` – Ignores schema version differences.
- `/target:domain` – Resets the Default Domain Policy.

## Verification

After executing the command, I checked the previously modified policies and confirmed that they had returned to the **Not Configured** state.

## YouTube Video Reference

[Watch the Practical Demonstration](PASTE_YOUR_YOUTUBE_VIDEO_LINK_HERE)
