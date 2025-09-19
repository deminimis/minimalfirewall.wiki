Welcome to Minimal Firewall! This guide will walk you through the core features of the application and how to use it to secure your computer.

## The Core Concept: Lockdown Mode

The central feature of Minimal Firewall is its **Lockdown Mode**, controlled by the padlock icon in the main window's bottom-left corner.

- **Locked (Padlock is green):** This is the secure, default-deny mode. When active, all outbound network connections are blocked unless you have explicitly created an "Allow" rule for that application. Any new connection attempt from an unknown application will be stopped and will require your approval.
    
- **Unlocked (Padlock is white or black):** In this state, the firewall returns to the default Windows behavior, which typically allows outbound connections. This is useful if you need to temporarily disable the block-by-default policy for troubleshooting.
    

The goal is to run the application in Lockdown Mode and build a list of trusted applications over time.

## The Main Interface

The application is organized into tabs on the left side of the window. You can navigate between different functions by clicking these tabs.

### Dashboard Tab

This is your primary control center when Lockdown Mode is active. When the firewall blocks a new, unknown connection attempt, the application responsible will appear in this list.

For each pending connection, you have three immediate actions:

- **Allow:** Creates a permanent "Allow" rule for the application's outbound connections. The application will be trusted and will not trigger an alert again.
    
- **Block:** Creates a permanent "Block" rule. This is useful for applications you never want to allow internet access.
    
- **Ignore:** Temporarily snoozes notifications for the application for a few minutes. The connection remains blocked, but the app won't keep generating new entries on the dashboard immediately.

- **Temporarily allow:** Let's you set an allow or a certain period of time; after which it deletes the rule. 

- **Create Wildcard Rule:** Let's you choose a folder to auto block or allow for all .exe in that folder and subfolders. You can also specify the name of certain .exe to be affected only. 

- **Trust Publisher:** If you have this turned on in the settings, you can trust certain publishers, so that their apps (signed with their digital certs) are always allowed. 
    

### Rules Tab

This tab provides a comprehensive list of all firewall rules managed by the application. You can filter the view to see specific types of rules:

- **Service:** Rules for background Windows Services.
    
- **UWP:** Rules for Microsoft Store / Universal Windows Platform applications.
    
- **Wildcard:** Rules that apply to all executables within a specific folder.
    
- **Advanced:** Detailed rules that may specify protocols, ports, or IP addresses.
    

You can right-click on any rule in this list to

**delete it** or modify its status (e.g., change from "Allow" to "Block").

### Audit Tab

This tab shows a list of firewall rules that were created, modified, or deleted by external processes—not by Minimal Firewall. This is a powerful feature for monitoring if other software is silently changing your security settings. For each detected change, you can:

- **Accept:** Acknowledges the rule and incorporates it into the main group, treating it as a trusted rule.
    
- **Delete:** Removes the foreign rule from the Windows Firewall.
    
- **Ignore:** Acknowledges the rule and hides it from future scans, without deleting or accepting it.
    

### Groups Tab

This tab lists all firewall rule groups you have created. You can quickly enable or disable an entire group of rules with a single click of the toggle switch, which is useful for managing related applications together.

### Live Connections Tab

This tab provides a real-time monitor of all active TCP network connections on your system. It displays the

**Process Name**, **Remote Address**, and **Remote Port** for each connection. You can right-click any connection to:

- **Kill Process:** Immediately terminate the process responsible for the connection.
    
- **Block Remote IP:** Create a new firewall rule to block all future connections to that specific remote IP address.
    

## Creating Rules

You can proactively create rules from the **Rules** tab:

- **Create Rule:** Opens a dialog allowing you to create a simple rule for a specific program or a wildcard rule for an entire folder.
    
- **Advanced Rule:** Opens a powerful editor where you can define every aspect of a rule, including direction, protocol, ports, local/remote IP addresses, and more.
    

### Settings Tab

This tab contains various options to configure the application's behavior:

- **Close to tray:** When checked, closing the window minimizes the app to the system tray instead of exiting.
    
- **Start with Windows:** If checked, the application will run automatically when you log in.
    
- **Dark Mode:** Toggles the application between light and dark themes.
    
- **Enable pop-up notifications:** In addition to appearing on the Dashboard, blocked connections will trigger a pop-up window for immediate action.
    
- **Enable logging:** Creates log files in the application's folder for troubleshooting purposes.
    
- **Enable Live Connections:** Toggles the real-time traffic monitor on the Live Connections tab.


# Uninstall

It's a portable app, so there is nothing to install. But if you want to delete all MFW rules, then open Powershell as admin and type: `Remove-NetFirewallRule -Group "Minimal Firewall*", "Minimal Firewall - MFW", "Minimal Firewall (Wildcard) - MFW"`

Alternatively, if you want to revert Windows Firewall to default, go to the settings tab and click Open Windows Firewall. On the right you should see a setting that says "Restore Default Policy." 