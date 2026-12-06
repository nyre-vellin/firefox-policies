Here is a complete, ready-to-paste `README.md` with cross-platform installation guides for Linux, Windows, and macOS.

```markdown
# Firefox Policies

A custom `policies.json` configuration for hardening and customizing Mozilla Firefox across Linux, Windows, and macOS.

## Quick Start

1. Download or clone this repository:
   ```bash
   git clone [https://github.com/nyre-vellin/firefox-policies.git](https://github.com/nyre-vellin/firefox-policies.git)
   cd firefox-policies

```

2. Copy `policies.json` to the appropriate directory for your operating system (see below).
3. Restart Firefox.
4. Open `about:policies` in the address bar to verify your policies are active and free of syntax errors.

---

## Installation by OS

### Linux

#### Native Package (`.rpm`, `.deb`, Tarball)

Place the file in the system-wide policies directory (recommended so it persists across updates):

```bash
sudo mkdir -p /etc/firefox/policies
sudo cp policies.json /etc/firefox/policies/policies.json

```

*(Alternatively, you can place it in `<firefox-install-dir>/distribution/policies.json`, such as `/usr/lib/firefox/distribution/policies.json`.)*

#### Flatpak

Check your architecture and branch with `flatpak list --app --columns=application,arch,branch` (usually `x86_64` and `stable`).

* **System-wide Flatpak:**
```bash
sudo mkdir -p /var/lib/flatpak/extension/org.mozilla.firefox.systemconfig/x86_64/stable/policies
sudo cp policies.json /var/lib/flatpak/extension/org.mozilla.firefox.systemconfig/x86_64/stable/policies/

```


* **User Flatpak (`--user`):**
```bash
mkdir -p ~/.local/share/flatpak/extension/org.mozilla.firefox.systemconfig/x86_64/stable/policies
cp policies.json ~/.local/share/flatpak/extension/org.mozilla.firefox.systemconfig/x86_64/stable/policies/

```



---

### Windows

1. Navigate to your Firefox installation directory (default: `C:\Program Files\Mozilla Firefox\`).
2. Create a folder named `distribution` if it does not already exist.
3. Copy `policies.json` into that folder:
```text
C:\Program Files\Mozilla Firefox\distribution\policies.json

```



> **Note:** If Firefox is already managed via Windows Group Policy (GPO), `policies.json` will be ignored.

---

### macOS

> **Warning:** Placing `policies.json` directly inside `Firefox.app/Contents/Resources/distribution/` modifies the application bundle and breaks its code signature, which can cause macOS Gatekeeper to block Firefox as "damaged."

For macOS, Mozilla recommends using a **configuration profile** (`.plist` / `.mobileconfig`) or `defaults write` for the `org.mozilla.firefox` preference domain:

1. Enable enterprise policies system-wide:
```bash
sudo defaults write /Library/Preferences/org.mozilla.firefox EnterprisePoliciesEnabled -bool TRUE

```


2. Convert or map the keys from `policies.json` into a `.plist` / `.mobileconfig` profile using [Mozilla's policy templates](https://github.com/mozilla/policy-templates) and install it at the device scope.

*(If you still choose to test with `policies.json` directly, the path is `/Applications/Firefox.app/Contents/Resources/distribution/policies.json`.)*

---

## Verification & Troubleshooting

* **Check Active Policies:** Open `about:policies` in Firefox.
* **Active:** Lists all successfully applied policies.
* **Errors:** Displays any JSON formatting issues or invalid policy names.


* **Policy Reference:** For a full list of supported options and syntax, see the [Mozilla Policy Templates repository](https://github.com/mozilla/policy-templates).

```

<FollowUp label="Want me to add a section documenting your specific policies if you paste your policies.json?" query="Here is my policies.json — update the README to document what each policy does."/>

```
