The following commands can be executed via context menus and/or the [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette).

## General

| Name | Description |
| --- | --- |
| Add SPL Application | Adds a SPL application to a SPL application set. Learn more [here](Working-with-SPL-application-sets#adding-a-spl-application-to-a-spl-application-set). |
| Build SPL Applications | Builds SPL applications in a SPL application set. Learn more [here](Working-with-SPL-application-sets#building-and-submitting-spl-applications-in-a-spl-application-set). |
| Build and Submit SPL Applications | Builds and submits SPL applications in a SPL application set. Learn more [here](Working-with-SPL-application-sets#building-and-submitting-spl-applications-in-a-spl-application-set). |
| Create SPL Application | Creates a minimal SPL application containing a `.spl` file and an `info.xml` file. Learn more [here](Working-with-SPL-applications#creating-a-spl-application). |
| Create SPL Application Set | Creates a XML file (`ApplicationSet_*.properties`) that references a collection of SPL applications. Learn more [here](Working-with-SPL-application-sets#creating-a-spl-application-set). |
| Remove Build Output Channels | Removes build output channels that are automatically created in the OUTPUT panel after executing build commands. |

## Build

| Name | Description |
| --- | --- |
| Build | <ul><li>Builds SPL application(s) from source.</li><li>Downloads the Streams application bundle(s) (`.sab`) to the project's `output` directory.</li><li>Only available for `.spl` and `Makefile` files.</li><li>Keyboard shortcut: `Ctrl+Alt+B` (Windows/Linux), `Command+Option+B` (macOS)</li></ul> |
| Build and Submit Job(s) | <ul><li>Builds SPL application(s) from source.</li><li>Submits the Streams application bundle(s) (`.sab`) to a Streams instance.</li><li>Only available for `.spl` and `Makefile` files.</li><li>Keyboard shortcut: `Ctrl+Alt+S` (Windows/Linux), `Command+Option+S` (macOS)</li></ul> |
| Submit Job(s) | <ul><li>Submits the Streams application bundle(s) (`.sab`) to a Streams instance.</li><li>Only available for `.sab` files.</li></ul> |
| Build Edge Application Image | <ul><li>Builds a Docker image that can be deployed to edge systems.</li><li>Requires an IBM Cloud Pak for Data deployment with edge application image builds enabled.</li><li>Keyboard shortcut: `Ctrl+Alt+E` (Windows/Linux), `Command+Option+E` (macOS)</li><li>Learn more [here](Building-an-edge-application).</li></ul> |

## Environment

| Name | Description |
| --- | --- |
| Open IBM Streams Console | <ul><li>Opens the IBM Streams Console in a web browser.</li><li>Only available when the version of the default Streams instance is: *IBM Cloud Pak for Data deployment* or *IBM Streams standalone deployment*.</li></ul>  |
| Open IBM Streaming Analytics Console | <ul><li>Opens the IBM Streaming Analytics Console in a web browser.</li><li>Only available when the version of the default Streams instance is: *IBM Streaming Analytics on IBM Cloud*.</li></ul> |
| Open IBM Cloud Pak for Data Dashboard | <ul><li>Opens the IBM Cloud Pak for Data Dashboard in a web browser.</li><li>Only available when the version of the default Streams instance is: *IBM Cloud Pak for Data deployment*.</li></ul> |
| Open IBM Cloud Dashboard | <ul><li>Opens the IBM Cloud Dashboard in a web browser.</li><li>Only available when the version of the default Streams instance is: *IBM Streaming Analytics on IBM Cloud*.</li></ul>
| Show Job Graph | <ul><li>Shows the Streams job graph for monitoring jobs.</li><li>Only available when the version of the default Streams instance is: *IBM Cloud Pak for Data deployment* or *IBM Streams standalone deployment*.</li></ul> |
| Set IBM Streams Toolkit Paths | Updates the [**Toolkit Paths**](./Settings) setting. |
| List Available IBM Streams Toolkits | Displays the build service toolkits and local toolkits specified in the [**Toolkit Paths**](./Settings) setting. |
| Refresh IBM Streams Toolkits | Fetches the build service toolkits and picks up changes to the [**Toolkit Paths**](./Settings) setting. |
| Add Toolkit to Streams Build Service | <ul><li>Adds a toolkit to the Streams build service that can be used in streaming applications.</li><li>Only available when the version of the default Streams instance is: *IBM Cloud Pak for Data deployment* or *IBM Streams standalone deployment*.</li><li>Learn more [here](Working-with-toolkits#adding-a-toolkit).</li></ul> |
| Remove Toolkits from Streams Build Service | <ul><li>Removes one or more toolkits from the Streams build service.</li><li>Only available when the version of the default Streams instance is: *IBM Cloud Pak for Data deployment* or *IBM Streams standalone deployment*.</li><li>Learn more [here](Working-with-toolkits#removing-a-toolkit).</li></ul> |

## Streams Explorer

| Name | Description |
| --- | --- |
| Add Instance | Add a Streams instance to the Streams Explorer view. |
| Remove Instances | Remove a Streams instance from the Streams Explorer view. |
| Refresh Instances | Refresh the Streams instances in the Streams Explorer view. |