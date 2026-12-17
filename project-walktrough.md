# SecureStego project walkthrough

SecureStego is a local research demo for hiding an image inside another image, recovering an approximate copy, and comparing image quality. A React UI sends multipart requests to Flask. Pillow reads and writes the steganographic images, OpenCV handles enhancement and metrics, and the cryptography package wraps a recovery key for the optional RSA workflow. SMTP delivery is optional.

## Architecture and repository map

```mermaid
flowchart LR
    UI[React pages] -->|Multipart requests| Vite[Vite /api proxy]
    Vite --> Flask[Flask routes]
    Flask --> Pillow[Embed and recover images]
    Flask --> CV[CLAHE, histogram and PSNR]
    Flask --> RSA[RSA key wrapping]
    Flask --> SMTP[Optional Gmail SMTP delivery]
    Flask <--> Disk[Uploads and outputs]
```

| Surface | Where to look | Responsibility |
| --- | --- | --- |
| Browser bootstrap | `index.html`, `src/main.tsx`, `src/App.tsx` | Mount React and the theme provider. App state switches between Home, Encrypt, Decrypt, and About without URL routing. |
| Navigation and styling | `Navbar.tsx`, `Footer.tsx`, `Home.tsx`, `About.tsx`, `src/index.css`, Tailwind and PostCSS configs | Navigation, landing content, feature explanations, styles, and theme-aware layout. |
| Theme | `src/contexts/ThemeContext.tsx` | Defaults to dark, stores the choice as `theme` in browser local storage, and updates the root class. |
| Embed workflow | `src/pages/Encrypt.tsx` | File preview, bit depth, optional key and email inputs, results, download and histogram comparison. |
| Recover workflow | `src/pages/Decrypt.tsx` | Password/RSA modes, raw output, optional enhancement, original-image input for PSNR, and reset. |
| Reusable input and chart | `src/components/FileUpload.tsx`, `HistogramChart.tsx` | Image picker and drag/drop, preview and clear actions, and per-channel canvas charts. The upload copy mentions 10 MB, while the component does not enforce that size. |
| HTTP and disk | `backend/app.py` | Registers routes, processes multipart fields, saves files under `backend/uploads/` and `backend/outputs/`, and serves result URLs. Paths are resolved from the backend file. |
| Image analysis | `backend/clahe_enhance.py` | Transforms and measures image bytes without HTTP or SMTP dependencies. |
| Tooling | `package.json`, lockfile, Vite/TypeScript/ESLint configs, `backend/requirements.txt` | Node build and checks, Vite proxy, and Python dependencies. NumPy comes in through OpenCV and is imported directly. Supabase appears in the JS manifest without a runtime client in `src/`. No application database or account system is wired up. |
| Evaluation | `backend/test_pipeline.py`, sample cover/secret directories, tracked output files | Scripted synthetic round trip and historical manual/demo fixtures. Treat old files as data, with provenance that may differ from current code. |
| Research and demo | `README.md`, `PROJECT_REPORT.md`, `research/`, `Results.ipynb`, `Video` | README and detailed historical report, literature-review Word document and PDF papers, one plotting notebook with hard-coded comparison series, and a Drive link. The notebook's five-bit series is historical. Current server support is 1–4 bits. |
| Agent maintenance | `AGENTS.md`, `AGENT.md`, optional `docs/skills/` and `agent-resources/` | Startup guidance, handbook entry point, local workflow index, and upstream source clones. |

## Run from a Windows checkout

Use Node and npm with the checked-in lockfile, and a Python version with compatible wheels for Pillow, OpenCV, NumPy and cryptography. The current local environment was checked with Python 3.14.6 and Vite 5.4.8.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
npm.cmd ci
```

Backend terminal, from the repository root:

```powershell
$env:PYTHONIOENCODING = 'utf-8'
.\.venv\Scripts\python.exe -B -m flask --app backend/app.py run --host 127.0.0.1 --port 5000
```

Frontend terminal:

```powershell
npm.cmd run dev
```

Open the URL printed by Vite. Flask's `GET /` reports backend health at `http://127.0.0.1:5000/`. The browser sends relative `/api` requests through the Vite proxy configured for `http://localhost:5000`. The UTF-8 environment setting also supports the warning printed with absent SMTP config on Windows. Running `backend/app.py` directly uses Flask's debug server on all interfaces.

SMTP reads `SMTP_SENDER_EMAIL` and `SMTP_SENDER_PASSWORD` from the process environment or `backend/.env`. Use authorized local credentials for a deliberate email test and leave the recipient empty for ordinary development. The application uses Gmail on port 587 with STARTTLS. Production use would require serving the frontend build and routing same-origin `/api` to Flask separately from the Vite development proxy.

## Image lifecycle

1. **Embed.** The browser previews a cover image and a secret image. Flask sanitizes names and stores both inputs. The helper converts them to RGB and resizes the secret to the cover dimensions. Each stego channel keeps the cover's upper bits and stores the corresponding secret bits in its lower positions. Source red goes into cover blue, green into red, and blue into green. The default depth is 2. A higher depth retains more secret detail and changes more cover bits. The output is a PNG, with a UTF-8 password suffix appended after the image data.
2. **Distribute.** The UI gets a result URL, then separately requests RGB histograms for the cover and stego images. If a PEM public key was submitted, the server wraps the password with RSA-OAEP using SHA-256 and returns the Base64 string. An optional email carries the stego attachment and the wrapped key if available. Email errors are returned alongside successful embedding. Keep the original output bytes for recovery.
3. **Recover.** Password mode supplies the password directly. RSA mode sends a private PEM file and the encrypted key to Flask, which unwraps the password in memory. The shared extractor checks the suffix when a password is supplied, reverses the channel mapping, and shifts the retained bits back into the upper positions. The receiver supplies the same bit depth used to embed. Matching depth preserves the expected quantized image at the cover size. JPEG recompression, resizing, screenshots and PNG re-encoding can destroy pixel bits or remove the suffix.
4. **Enhance and compare.** After recovery, the UI can post the raw image to CLAHE. OpenCV applies local contrast correction directly to grayscale or to the lightness channel in LAB for color images, with an alpha-handling branch for RGBA. The raw and enhanced images are separate results. Enhancement can change perceived contrast while PSNR moves in either direction. PSNR compares against the optional original secret and resizes mismatched inputs to the smaller width and height. The histogram comparison shows the distribution of channel intensities. It does not measure confidentiality.

### Demo paths

- **Password demo:** Choose two synthetic images with distinct filenames, an explicit ASCII test password and a depth. Submit without email or RSA, download the stego PNG, then recover it with the same password and depth. Compare the result with the original to see quantization and resizing.
- **RSA demo:** Obtain a disposable public/private key pair from the demo key endpoint or local key tooling. Paste the public PEM on Encrypt, retain the returned Base64 key, and supply it with the private PEM in the Decrypt RSA form. The key endpoint returns both PEMs and is separate from the main UI flow. The repository's sample PEMs are unsuitable as private credentials.
- **Quality demo:** After recovery, run enhancement and compare both outputs against a single original. Report which images and dimensions were compared. The notebook plots historical values and is independent of the running app.

## HTTP contract

All POST bodies are multipart. The browser uses the exact field casing below. Where present, `bitDepth` is parsed as an integer and defaults to `2`.

| Method and path | Request | Success response |
| --- | --- | --- |
| `GET /` | None | `status` |
| `GET /api/generate-keys` | None | `privateKeyPem`, `publicKeyPem` |
| `POST /api/embed` | Files `coverImage`, `secretImage`. Fields `password`, `email`, `receiverPubKey`, `bitDepth` | `message`, `stegoImageUrl`, `keyStrategy`, optional `encryptedKey` and `emailError` |
| `POST /api/recover` | File `stegoImage`. Fields `password`, `bitDepth` | `message`, `recoveredImageUrl` |
| `POST /api/recover-rsa` | Files `stegoImage`, `privateKeyFile`. Fields `encryptedKey`, `bitDepth` | `message`, `recoveredImageUrl` |
| `POST /api/histogram` | File `image` | `histogram` with `red`, `green`, `blue` arrays of 256 counts each |
| `POST /api/enhance` | File `image`. Optional `clipLimit` (2.0), `tileGridSize` (8, used for both dimensions) | `message`, `enhancedImageUrl` |
| `POST /api/psnr` | Files `original`, `compared` | `psnr` rounded to four decimals and `unit` set to `dB` |
| `POST /api/ai-recover` | File `image` | Legacy CLAHE alias with its own `enhancedImageUrl` |
| `GET /api/stego/<filename>`, `/api/recovered/<filename>`, `/api/enhanced/<filename>`, `/api/ai-image/<filename>` | Result filename | Image bytes served from outputs with PNG MIME type |

Typical validation failures return `400` with an `error` message, wrong keys can yield `401`, missing results return `404`, and processing failures can return `500`. The exact status depends on the handler. The frontend uses `response.ok` and the returned message fields to decide what feedback to show.

## Current limitations and troubleshooting

| Symptom or design concern | Which behavior to check |
| --- | --- |
| Request never reaches Flask | Check the Flask health URL, Vite proxy target and browser Network tab. Relative API URLs need a reverse proxy on a deployed frontend. |
| Recover output is noisy | Use the original stego PNG bytes and identical bit depth. Old artifacts may come from earlier experiments. A depth mismatch can produce a successful response with degraded output. |
| Password fails after copy/paste | Embed strips surrounding whitespace while password recovery uses the supplied value. The helper writes UTF-8 bytes and reads by character count, which can reject non-ASCII passwords. |
| Recovery key is unavailable | Embed generates a password when omitted and does not return it in plaintext. Without successful RSA wrapping, the UI has no returned key for recovery. RSA wrapping failures during embed are logged while the result can still succeed. |
| Email fails but a file exists | Embedding completes first. Check the response's `emailError` and local SMTP configuration, with secrets redacted. Blind retries can resend mail. |
| Unexpected data or file overwrite | Filenames are sanitized but reused in a shared upload/output store. Equal names can collide across fields or requests. There is no per-user storage, ownership check, retention policy or configured upload cap in the app. |
| Confidentiality claims | The password is stored as a plaintext suffix and the image payload uses LSB embedding. RSA protects the separately transported wrapped key. The demo has no authenticated image encryption. It also exposes generated private PEMs through the demo key endpoint and enables broad CORS. |
| Repository exposure | Git tracks the backend environment file, sample private key, bytecode, uploads, and outputs. Treat any real credentials as exposed and rotate them through the owner. Ignoring files only affects future untracked files. Keep cleanup and any history rewrite separately authorized. |

## Checks and maintenance

```powershell
npm.cmd run typecheck
npm.cmd run lint
npm.cmd run build
```

The frontend manifest has no test script. Lint covers app TypeScript and excludes cloned tooling. The typecheck covers the app configuration and does not check Python. A browser smoke check should cover file selection, submit, retrieval of the returned image, wrong-key feedback where applicable, enhancement, and reset. Check mobile layout if controls change.

At the time of this walkthrough, the frontend typecheck and production build passed. ESLint reported one existing Fast Refresh warning in `ThemeContext.tsx`. The isolated Python pipeline matched 100% of the expected quantized channel values. A Flask test-client smoke covered health, key generation, embedding, both recovery endpoints, result downloads, histogram, enhancement and PSNR. Browser interaction and live SMTP delivery were outside that smoke check.

The existing Python script compares a synthetic 2-bit round trip to expected quantized RGB values and checks PNG magic. Its final pixel-failure message does not force a nonzero exit, so read the output. Run it from an isolated copy to avoid rewriting tracked fixtures:

```powershell
$demoDir = Join-Path ([IO.Path]::GetTempPath()) ('stego-demo-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $demoDir | Out-Null
Copy-Item -LiteralPath backend/app.py,backend/clahe_enhance.py,backend/test_pipeline.py -Destination $demoDir
$env:PYTHONIOENCODING = 'utf-8'
.\.venv\Scripts\python.exe -B (Join-Path $demoDir 'test_pipeline.py')
```

For an API change, exercise Flask's test client with synthetic multipart bodies and disposable directories. Assert the response schema and that the downloaded image decodes. Cover valid depths, malformed data, the intended error status, and old artifact compatibility where relevant. Stub SMTP and use fresh keys for RSA checks. For an enhancement or metric change, compare raw output first, then test grayscale/color inputs and dimensions and verify units.

## Using the three toolkits with an autonomous coding agent

Use **one project-level router and one workflow per task**. Start Codex from the repository root in a fresh session. Codex discovers [AGENTS.md](AGENTS.md), which asks the model to search the local index and relevant upstream source before editing when those resources are available. The requested [AGENT.md](AGENT.md) links to that canonical file. This is instruction-driven routing. It needs no hook, always-on service, or global installation. [Codex project instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

| Local source | Checkout observed | When to use it |
| --- | --- | --- |
| `agent-resources/gstack` | `7c20d31` | Engineering plan review, diff review, or local browser QA when a task needs that workflow. Use its README and selected skill as references. |
| `agent-resources/cursor-plugins/pstack` | `21fd23b` | Focused playbooks for investigation, bug fixing, features, measured performance work, or refactoring. The sparse checkout comes from the parent `cursor/plugins` repository. |
| `agent-resources/andrej-karpathy-skills` | `2c60614` | Always-on principles for clear assumptions, simple code, narrow diffs and verifiable goals. The repo has a `CLAUDE.md` and a portable `skills/karpathy-guidelines/SKILL.md`. The principles are already reflected in project guidance. |

Start with a normal prompt such as “Fix the stale histogram after a second upload. Reproduce with synthetic images and verify both upload attempts through the UI.” The project router should identify the relevant bug-fix and UI paths. For a read-only review, say “Review the current diff for regressions and point to the covering check.” A practical acceptance test is to open a fresh session and ask it to identify the local workflow for each prompt and name the first files it would inspect.

### When to install a native skill

- **Codex:** Start with the project router. For a repeatedly used workflow, place a reviewed standalone skill directory with its dependencies under `.agents/skills/` and give it a distinctive name and precise trigger. Codex can select discovered skills implicitly or via a `$skill-name` mention. Clones and `docs/skills/` are searched by the router only. Gstack has its own `setup --host codex` installer for runtime-backed skills. Its Windows docs describe `setup.ps1`, Git Bash or WSL, Bun, and Node. Check the installer footprint before using it. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills) · [gstack install guide](https://github.com/garrytan/gstack/blob/7c20d31/docs/install.md)
- **Cursor:** If you want pstack's native routing, use `/add-plugin pstack`, run `/setup-pstack`, and select `/poteto-mode` for a task that benefits from it. Playbook Markdown is useful in Codex while Cursor-only integrations depend on their host. [pstack README](https://github.com/cursor/plugins/blob/21fd23b/pstack/README.md)
- **Team usage:** Commit the project instructions, walkthrough and the local skill library if the team wants shared routing. Each developer can clone or refresh references locally. Upgrade deliberately, compare the workflow files, and retest a few representative prompts before promoting a change. The nested clones are Git-ignored and have independent Git histories.

### Recreate the local library on a fresh checkout

```powershell
New-Item -ItemType Directory -Force agent-resources | Out-Null
git clone --depth 1 https://github.com/garrytan/gstack.git agent-resources/gstack
git clone --depth 1 --branch main --filter=blob:none --sparse https://github.com/cursor/plugins.git agent-resources/cursor-plugins
git -C agent-resources/cursor-plugins sparse-checkout set pstack
git clone --depth 1 https://github.com/multica-ai/andrej-karpathy-skills.git agent-resources/andrej-karpathy-skills
```

These commands fetch current repository tips. Use `git -C <checkout> rev-parse HEAD` to record exact revisions when comparing agent runs. For unattended work, define the requested outcome and measurable checks in the prompt. Leave the agent free to read, edit and verify within scope. Keep publishing, merging, external messaging and production actions tied to explicit authorization.
