## The Core Concept: Lockdown Mode

The central feature of Minimal Firewall is **Lockdown Mode**, controlled by the padlock icon in the main window's bottom-left corner.

- **Locked (Padlock is green):** This is the secure, default-deny mode. When active, all outbound network connections are blocked unless you have explicitly created an "Allow" rule for that application. Any new connection attempt from an unknown application will be stopped and will require your approval.
    
- **Unlocked (Padlock is white/black):** In this state, the firewall returns to the default Windows behavior, which allows outbound connections. This is useful if you need to temporarily disable the block-by-default policy for troubleshooting.
    

The goal is to enable Lockdown Mode and build a list of trusted applications over time.

## Your First Steps

1. Launch the application.
    
2. Click the **padlock icon** to enable Lockdown Mode. The icon will turn green.
    
3. Go about your normal computer use. When a program needs internet access for the first time, it will be blocked.
    
4. Handle the alert on the **Dashboard** tab or via a pop-up to allow or block it.
    

## Handling Connection Alerts

When Lockdown Mode blocks a new connection, you will be notified in one of two ways, which can be configured in the Settings tab.

1. **Dashboard Alert (Default):** The blocked application appears in a list on the **Dashboard** tab.
    
2. **Pop-up Notification:** An immediate pop-up window appears, demanding action.
    

For each blocked application, you have several options:

- **Allow:** Creates a permanent rule to allow all future outbound connections for this program.
    
- **Block:** Creates a permanent rule to block all future outbound connections for this program.
    
- **Ignore:** Dismisses the alert for a few minutes. The connection remains blocked, and the application will not generate new alerts during this time.
    
- **Allow Temporarily:** By right-clicking an item (or using the drop-down in the pop-up), you can allow the connection for a set duration (e.g., 5 minutes, 1 hour). After the time expires, the temporary rule is automatically deleted.
    
- **Create Wildcard Rule:** This allows you to create a rule for an entire folder, which is ideal for programs that update frequently.
    
- **Trust Publisher:** If the application is digitally signed, you can choose to always trust the publisher. Any application signed by that same publisher will be automatically allowed in the future.
    

## Managing Your Firewall Rules

The main interface is organized into several tabs for managing and monitoring your rules.

### Rules Tab

This tab provides a comprehensive list of all firewall rules managed by the application. You can filter the view using the checkboxes at the top to show specific rule types like Programs, Services, UWP apps, or Wildcard rules.

Right-clicking a rule allows you to:

- **Allow/Block:** Change the rule's action for inbound or outbound connections.
    
- **Edit Rule:** Open the advanced rule editor to modify any aspect of the rule.
    
- **Delete Rule(s):** Permanently remove the selected rule(s).
    
- **Open File Location:** If the rule applies to a specific program, this opens its location in File Explorer.

#### Domain Blocking
Domain blocking allows you to control network traffic using specific hostnames, such as example.com or api.example.com, rather than manually entering IP addresses. Minimal Firewall resolves each hostname to its current IP addresses and creates the corresponding Windows Firewall rules.

Because Minimal Firewall primarily operates in a default-deny Lockdown Mode, Allow and Block domain rules serve different purposes:

- **Allow Domain Rules:** An Allow domain rule permits an application to connect to the IP addresses currently associated with a specific hostname. In Lockdown Mode, this can provide more limited access than creating a general Allow rule for the application. If another rule already grants the application broader network access, the domain rule does not restrict that broader rule.
    
- **Block Domain Rules:** A Block domain rule prevents an application from connecting to the IP addresses currently associated with a specific hostname. This is useful when an application has general internet access but should be prevented from reaching a particular destination. Windows Firewall block rules take precedence over conflicting allow rules.
    
- **Exact Hostnames Required:** Domain wildcards are not currently supported. Enter each hostname separately, such as `example.com`, `api.example.com`, and `ads.example.com`. An entry such as `*.example.com` cannot be resolved and will be rejected. Adding `example.com` does not automatically include its subdomains.
    

> **Web browsers:** Firewall-level domain rules may not work reliably for web browsers. Modern browsers may use encrypted DNS, shared connections, content delivery networks, and other connection-routing techniques. Consider using a browser extension such as uBlock Origin or a DNS filtering service to control websites, advertisements, and trackers within a browser.

> **VPN and proxy clients:** These applications may tunnel network traffic through an intermediary. Minimal Firewall may see only the connection to the VPN or proxy server rather than the final destinations being accessed through it.

> **Encrypted DNS tools:** An application that uses its own DNS resolver, including custom DNS-over-HTTPS or DNS-over-TLS clients, may resolve hostnames independently of the operating system. Minimal Firewall's domain rules are based on the IP addresses it resolves for the configured hostname and do not inspect an application's DNS requests.

> **Antivirus web shields:** Some security suites route web traffic through a local proxy for inspection. In that configuration, Minimal Firewall may see the connection as originating from the antivirus or proxy process rather than from the original application.

### Wildcard Rules Tab

Here you can manage rules  that use file-path patterns to cover executables locate in specific folders. This is useful for portable applications and programs that place updated executables in changing subfolders. You can add, edit, or delete file-path wildcard rules from this screen.

File-path wildcard examples:

|**Rule Type**|**Input Pattern**|**Matches ✅**|**Does Not Match ❌**|
|---|---|---|---|
|**Folder**|`C:\Games\*`|`C:\Games\Steam`<br><br>  <br><br>`C:\Games\Epic`|`C:\Work\Docs`|
|**Folder**|`C:\Users\*\AppData`|`C:\Users\John\AppData`<br><br>  <br><br>`C:\Users\Admin\AppData`|`C:\Users\Public\Docs`|
|**File**|`*.exe`|`game.exe`<br><br>  <br><br>`launcher.exe`|`game.dll`|
|**File**|`app_v?.exe`|`app_v1.exe`<br><br>  <br><br>`app_v2.exe`|`app_v10.exe`|
|**Mixed**|`C:\Builds\*\Debug\*.exe`|`C:\Builds\ProjectA\Debug\run.exe`|`C:\Builds\ProjectA\Release\run.exe`|



### Groups Tab

This tab lists all custom rule groups you have created. You can quickly enable or disable an entire group of related rules with a single click of the toggle switch.

## Monitoring & Auditing

### Audit Tab

This tab acts as your historical ledger and security watchdog. It actively monitors for firewall rules created by Windows or third-party applications behind your back. Instead of requiring you to manually accept or quarantine every change, Minimal Firewall automatically intercepts and handles them to ensure your Lockdown Mode is never bypassed.

The grid features an Intervention column and is color-coded so you can see exactly what the firewall did:

- Auto-Disabled (OS) [Gray]: When Windows automatically creates a new "Allow" rule, Minimal Firewall silently disables it so your default-deny policy remains intact.

- OS Block Rule (Retained) [Red]: If Windows explicitly creates a "Block" rule, the app retains it by default for maximum security.

- User Allowed / Blocked [Green / Red]: Third-party rules that triggered a prompt and were handled by your input.

By right-clicking any entry in the ledger, you can manually Enable/Disable the rule, Delete it entirely, or Open File Location to investigate the associated program.
    

### Live Connections Tab

This tab provides a real-time monitor of all active TCP network connections on your system. It displays the process name, local and remote IP addresses, and the connection state. Right-clicking a connection lets you:

- **Kill Process:** Immediately terminate the process responsible for the connection.
    
- **Block Remote IP:** Instantly create a new firewall rule to block all future connections to that specific remote IP address.
    

## Settings & Maintenance

The **Settings** tab contains options to configure the application and perform maintenance tasks.

#### Behavior

- **Close to tray:** When checked, closing the window minimizes the app to the system tray instead of exiting.
    
- **Start with Windows:** If checked, the application will run automatically when you log in.
    
- **Dark Mode:** Toggles the application between light and dark themes.
    
- **Enable pop-up notifications:** Triggers a pop-up window for blocked connections in addition to the dashboard alert.
    
- **Enable Live Connections:** Toggles the real-time traffic monitor on the Live Connections tab.

- **Automatically disable OS block rules:** By default, Minimal Firewall disables OS Allow rules but retains OS Block rules for maximum safety. Checking this box forces the app to automatically disable ALL Windows-created rules, giving you absolute, granular control over your rule list.
    

#### Rule Management

- **Export Rules:** Saves all of your current Minimal Firewall rules (including standard, advanced, and wildcard rules) to a single JSON backup file.
    
- **Import & Add Rules:** Adds rules from a backup file to your existing rule set.
    
- **Import & Replace Rules:** Deletes all current Minimal Firewall rules before importing the rules from a backup file.
    
- **Clean Up Orphaned Rules:** Scans for and deletes rules that point to applications that no longer exist on your system.
    
- **Delete all Minimal Firewall rules:** Permanently removes all rules created by this application.
    
- **Revert Windows Firewall:** Resets your entire Windows Firewall configuration to its default state, deleting all custom rules from any source.
    

## Uninstalling

Because Minimal Firewall is a portable application, there is no formal uninstallation process.

1. To remove all rules created by the application, navigate to the **Settings** tab and click the **"Delete all Minimal Firewall rules"** button.
    
2. Close the application and delete the executable file (`MinimalFirewall.exe`) and any `.json` or `.txt` configuration files in the same folder.