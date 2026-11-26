# Dictation cleanup prompts

In Settings > Dictation > Transcript cleanup, enable cleanup. Select **Edit cleanup prompt** to open the JSON configuration. Select **Copy prompt for coding agent** to copy its path and editing instructions.

The file lives in Gojo's Application Support directory at `Gojo/Dictation/cleanup-prompts.json`. Sandboxed builds use their container's Application Support directory. The copied agent prompt contains the full path.

```json
{
  "globalPrompt": "Fix punctuation. Preserve identifiers, paths, and technical terms.",
  "appPrompts": {
    "com.apple.Terminal": "Remove filler words. Preserve command names and flags. Output only the transcript."
  }
}
```

An app prompt replaces the global prompt. An empty prompt uses the selected preset. Conversational and Formal remain available. Existing Casual selections migrate to Conversational. No script execution is supported.

Gojo reads the file at session start. The focused app selects the override. That choice remains fixed until the session ends, including continuous voice mode. File edits apply to the next session. To return to presets, set `globalPrompt` to an empty string and remove app overrides.

Custom prompts use Conversational output conventions. Gojo still checks model output for changed numbers, negations, identifiers, and command spans. Unsafe output or cleanup errors fall back to the original transcript after vocabulary and spoken-command processing. Cancellation still discards pending output.

Cleanup currently requires English output and S1-mini. Code and Literal intents bypass cleanup. This small normalization model can ignore complex instructions. The configuration does not enable cloud cleanup or change language support.

New files contain an empty global prompt, so opening customization preserves the selected preset. Each prompt is limited to 2,048 UTF-8 bytes.

Invalid JSON, unreadable files, prompts above that limit, and files above 64 KiB disable cleanup for that session. Settings shows the error. Dictation can still insert the raw transcript.

# Automated checks

The Dictation GitHub Actions workflow runs `make test-dictation` on an ARM macOS runner. It records the regression log as an artifact. Tests cover session races, cancellation, capture liveness, model ownership, cleanup fallback, target safety, and prompt configuration. These deterministic tests do not establish live microphone or insertion reliability.

Cua Spaces can host a separate macOS desktop for live tests. Install the CLI and Lume runtime. Let `cua sb create` check disk requirements for the selected image. Current macOS 26 images need roughly 59–60 GiB, including Cua's reserve. The quickstart's 40 GiB estimate is insufficient for those images. Preserve the disk safeguard.

Once a macOS Space is ready, install the required Xcode toolchain and a correctly signed Gojo build. Authorize Gojo's Microphone and helper Accessibility permissions inside the guest. Cua's own permissions do not authorize Gojo.

Run the existing live targets inside the guest:

```sh
make test-dictation-live
make test-dictation-shortcut-live
make test-dictation-secure-live
make test-dictation-model-live
```

Use `make test-dictation-real-microphone-live` only after confirming guest audio input. Synthesized model audio does not prove physical microphone capture. Live checks require an unlocked desktop. A permission skip must remain a skip, never a passing reliability result.
