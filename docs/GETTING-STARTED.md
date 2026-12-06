# Your first session

[Documentation](README.md) / Quick start

This guide assumes SilverZAgents is installed. If it is not, follow [Installation](INSTALL.md) first. Start with a small supervised task before increasing concurrency or session length.

Activate the protected app with your SilverZ key first. One license is bound to one PC; initial activation needs Internet and may request administrator approval. [Activation and Upgrade details](INSTALL.md#license-required)

## 1. Connect the browser you already use

Open Chrome, Edge, Brave or Cốc Cốc in the profile where you normally work. Keep the Facebook sign-in in that browser.

Open its extension management page and load the installed application's `extension` folder as an unpacked extension. All intended profiles on the PC can use that same folder. Check version **3.3.2**; Reload after updating an existing installation.

Open the intended Facebook tab. The extension supplies connection metadata so the panel can address the right browser/profile. Creating a new browser profile, copying cookies or providing a Facebook token is not required.

## 2. Prepare the brain

Choose **Online** and enter your own provider/model settings, **Offline** and select an installed model, or **Hybrid** for local-first generation with configured Online fallback. Follow [Models](MODELS.md) if readiness is unavailable.

The selected brain wakes when the app opens. Work still starts only when you explicitly press Run. Prepared content avoids an AI generation call, but the current application still requires brain readiness before starting a job.

## 3. Configure one clear task

For a first interaction test:

- Choose one connected profile.
- Select Home or Groups as the interaction scope.
- Choose reactions/comments and leave optional actions off until the basic flow is verified.
- Use a short time limit or a small item limit, with one run rather than a loop.
- Choose prepared content or contextual AI.

Prepared text is used literally. AI-generated text follows the authored source language; changing the interface language does not change the required reply language.

## 4. Start and observe

Start the session and open **Activity**. Check the selected connection, current phase, model and per-job counts. The cursor indicator belongs to the Agent's working tab; it is not a second operating-system mouse.

A Comment or Reply is recorded as submitted when Enter is acknowledged. The Agent does not wait for public visibility, and a counter is not proof of publication or approval.

If identity, destination, a user draft or a send result becomes uncertain, inspect the affected tab. Do not force the same send repeatedly.

## 5. Pause, stop or exit

**Pause** holds new work at a safe boundary; an in-flight action may finish first. Wait for the paused state before **Resume**. Counts and session identity are retained; time limits still run. **Stop** remains available while pausing or paused.


**STOP** ends the current work and revokes its active browser lease. It does not unload the application-owned Offline brain.

The window's **X** minimizes the application. Use **Settings → Exit application** for a full exit and shutdown of the owned local runtime.

## Next

[Workflows & limits](WORKFLOWS.md) · [Page/Profile management](MANAGEMENT.md) · [Troubleshooting](TROUBLESHOOTING.md)
