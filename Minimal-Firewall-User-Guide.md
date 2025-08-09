Welcome to Minimal Firewall! This guide will walk you through the core features of the application and how to use it to secure your computer.

## The Core Concept: Lockdown Mode

The central philosophy of Minimal Firewall is its **Lockdown Mode**. You control this with the padlock icon in the top-left of the main window.

**Locked (Padlock is Closed, Green Background):** This is the secure mode. In this state, all outbound network connections are blocked by default. Any application that tries to access the internet will be stopped until you explicitly approve it. The main status will read "Status: Locked Down".

**Unlocked (Padlock is Open):** In this state, the firewall returns to the default Windows behavior, allowing outbound connections. This is useful if you need to temporarily disable monitoring. The status will read "Status: Unlocked".


The goal is to run the application in Lockdown Mode and build a list of trusted applications over time.


## The Main Interface

The application is organized into a series of tabs. You can filter the contents of all lists at any time using the search box at the top of the window.

### The Pending Connections Tab

This is the most important tab and where you will spend most of your time when first using the app. When the firewall is locked, any application that attempts a new network connection will appear here.

For each pending connection, you have several actions:

* **Allow:** Creates permanent "Allow" rules for the application's inbound and outbound connections. The application will be permanently trusted and will not ask for permission again.
* **Block:** Creates permanent "Block" rules. This is useful for applications you never want to allow internet access.
* **Allow Temp...:** Clicking this button reveals a context menu allowing you to create a temporary rule for a set number of minutes (e.g., 1, 5, 10). This is perfect for installers or updaters that only need momentary access. After the time expires, the rule is automatically deleted.
* **Ignore:** Dismisses the notification for this application for a few minutes. The connection remains blocked, but the app won't keep generating new pending entries immediately.

**Right-Click Menu:** By right-clicking on a pending item, you can:

* **Create Wildcard Rule:** This allows you to create a rule that applies to future versions of a program, even if it's in a different folder. For example, you can create a rule for C:\Program Files\MyProgram, and then specify an .exe (or not). The path provided must be an actual valid path without wildcard symbols. The rule will apply to everything in that folder and subfolders (or just to every .exe with the exact name set).
 
* **Open File Location:** Shows you where the application's `.exe` file is located on your computer.

### Programs, Services, & UWP Apps Tabs

These tabs list all the applications and services that already have firewall rules created by you or another application.

* **Programs:** Shows standard applications (`.exe` files).
* **Services:** Shows background Windows Services that have network rules. The name shown is the service's Display Name.
* **UWP Apps:** Shows Microsoft Store / UWP applications. 

On these tabs, you can right-click one or more items to **Edit Rule(s)** (which opens a window to change their status to Allow/Block) or **Delete Rule(s)** to remove all associated firewall rules.

### Advanced, Wildcard, Foreign, & Undefined Programs Tabs

* **Advanced Rules:** This tab provides a detailed, technical view of all rules that are not associated with a specific program path, such as rules for ports or system services. You can right-click here to **Create Advanced Rule...** , which opens a powerful rule creation dialog. You can also open the main Windows Firewall console (`wf.msc`) from here.
* **Wildcard Rules:** Shows any wildcard rules you have created from the "Pending Connections" tab. You can right-click to delete them.
* **Undefined Programs:** This list is populated when you use the **"Scan Directory for Files..."** option from the main menu. It shows all executable files found in that directory that do not currently have any firewall rules. You can right-click them to create new rules.
* **Foreign Rules**: This list shows all the rules not created by Minimal Firewall. If you click "Acknowledge All Rules" at the top, the list is cleared, and then you can go back to monitor to make sure no rule was silently added later. 

***

### The Settings Menu (☰)

Clicking the "hamburger" menu icon in the top-left corner reveals several settings:

* **Close to Tray:** If checked, closing the main window will minimize it to the system tray icon instead of exiting the application.
* **Start on System Startup:** If checked, adds the application to your startup folder so it runs automatically when you log in to Windows.
* **Use Dark Mode:** Toggles between the light and dark themes.
* **Show System Rules:** When unchecked, this hides many of the default Windows rules from the lists, making it easier to see the rules you have created.
* **Enable Popups:** If checked, a notification window will pop up whenever a new connection is blocked, in addition to it appearing in the "Pending Connections" tab.
* **Enable Event Logging:** Creates a `user_log.txt` file in the application's folder that logs all actions, such as rule creation and setting changes, for troubleshooting.
* **Scan Directory for Files...:** Opens a folder picker to scan a directory for executables, which will then appear in the "Undefined Programs" tab


