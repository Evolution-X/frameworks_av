# Session postprocessing

For HIDL Effects 6.0 and 7.0, use named effects under `postprocess` in
`audio_effects.xml`. For AIDL, install an optional `audio_effects_policy.xml`
in an audio configuration directory such as `/vendor/etc`. AudioPolicy reads
the first readable file at startup, after loading the HAL defaults.
Use the lowercase implementation UUID exposed by the factory for each
insert effect, including the public UUID for a proxy. Example with
illustrative UUIDs:

```xml
<postprocess>
    <stream type="patch"/>
    <stream type="rerouting">
        <apply effect="01234567-89ab-cdef-0123-456789abcdef"/>
    </stream>
    <stream type="music">
        <apply effect="01234567-89ab-cdef-0123-456789abcdef" usage="non_game"/>
        <apply effect="12345678-9abc-def0-1234-56789abcdef0" usage="game"/>
    </stream>
</postprocess>
```

An explicit internal stream replaces its chain, including an empty chain.
An absent internal stream falls back to music. This applies only to playback
clients reaching session policy. Hardware patches do not gain audio tracks.
Unknown effects and duplicate streams or effects within a chain invalidate
the entire AIDL policy file. Omitting the file preserves the HAL defaults.

On music, `game` matches AUDIO_USAGE_GAME and `non_game` matches other usages.
In the AIDL file each music entry requires a filter. It updates that UUID in
place or appends a missing effect. Other HAL entries retain their order.
In HIDL an unfiltered entry applies to both. Effects run on a session, so
simultaneously active ports in one session share the union of their effects.
