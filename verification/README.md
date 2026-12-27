# Cherry Studio PR 29910 — avatar picker verification

## Desktop result — passed

[Download the side-by-side MP4 at half speed](https://raw.githubusercontent.com/Muqeet04/cherry-studio/bacd36fe7b555f4eef91bb55ae40f63821563697/verification/Cherry-29910-comparison.mp4)

Tested the PR head ae6bcb9a932a74bf1198e21f95cb3e8c14b3e54d on Ubuntu 26.04 x64 with Electron 45.8.2 in development mode and an isolated profile. A placeholder Ollama model named local-qa satisfied the form. No inference was required.

1. Open Extensions → Agents → New Agent, name the agent, select Manual create and choose local-qa. Open the avatar picker.
2. For the comparison, choose Cloud Puff and Violet. Open Custom color, click the saturation/brightness panel, then click Cobalt within 400 ms. Check aria-pressed on both buttons. The pre-fix run used the parent revision's AvatarPicker.tsx via Vite hot reload, the only production file changed in the PR. The PR file was restored before the second run.
3. Both runs initially selected Cobalt. The recorded intervals below are wall-clock measurements around automated mouse clicks, including input handling. The video is slowed for readability.

| Picker version | Click interval | First check | Settled check |
|---|---:|---|---|
| 38c8372e | 204 ms | Cobalt at 66 ms | Custom at 884 ms |
| ae6bcb9a | 231 ms | Cobalt at 67 ms | Cobalt at 844 ms |

In a separate PR run, the click interval was 200 ms. Cobalt stayed selected at 830 ms. Advanced through the wizard and created Cobalt QA. A read-only SQLite query returned `cherry-ip:cloud:cobalt` for the saved avatar. After a graceful Electron shutdown and fresh launch with the same profile, the editor showed Cobalt pressed and Custom color unpressed. The database value matched after shutdown. 

![Cobalt selected in the agent editor after restarting Electron](https://raw.githubusercontent.com/Muqeet04/cherry-studio/bacd36fe7b555f4eef91bb55ae40f63821563697/verification/Cobalt-after-restart.png)

Scope excludes packaged builds, ARM64, and external CI. The two media files are pinned to a separate commit in the contributor fork because direct attachments require upstream write access. The baseline comparison covers the picker only. Saving and restarting were tested on the PR.
