With UseSteamAuth disabled, correctly bound native lap completions were archived locally and never delivered. Separate native player/slot/session routing from Steam ticket verification so these attempts reach the existing durable pipeline. Preserve identityVerified=false and strict acceptance evidence; positive cut counts remain invalid.

Warn and count completions retained locally because native routing is missing. Expose the count in authenticated diagnostics.

Validation: all 136 plugin tests passed in Release against pinned AssettoServer v0.0.54; includes unauthenticated completion delivery, wrong-slot/local-only protection, cut exclusion, and durability checks. No server configuration changes or production restart performed.