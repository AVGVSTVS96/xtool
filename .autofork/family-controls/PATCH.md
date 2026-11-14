Provision the Family Controls capability (`com.apple.developer.family-controls`), which Screen Time apps and their DeviceActivity extensions need.

xtool turns off every capability on an App ID that isn't among the entitlement types it knows, so Family Controls, enabled on the developer site or not, never reached the profile and Screen Time APIs failed on device. Now it's a known paid capability, `FAMILY_CONTROLS`, and development profiles carry it.

Once upstream knows Family Controls, this patch is done.
