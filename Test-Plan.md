# Basic
* Can install successfully.
* Icon, extension name, publisher, version is correct.
* Can see changelogs in extension information page
* Have Azure Account as the extension dependency in extension information page.

# Features
**Prerequisite:** To test extension features, we need to have a terraform project.  
_If you don't have one, find it from: https://github.com/terraform-providers/terraform-provider-azurerm/tree/master/examples_

## Basic Command (local)

### Init
  
### Plan
  
### Apply
  
### Validate
  
### Refresh
  
### Destroy

## Basic Command (cloudshell)

### Init
  
### Plan
  
### Apply
  
### Validate
  
### Refresh
  
### Destroy
  

## Execute Test (local)
**Prerequisite:** This feature needs **Docker** installed and in the system path. If not, extension will tell user **Docker** is not installed.
### Lint
  
### E2E with SSH
  
### E2E without SSH
  
### Customize
  
## Execute Test (cloudshell)

### Lint
  
### E2E with SSH
  
### E2E without SSH
  
### Customize

## Visualize (local)
**Prerequisite:** This feature needs **Dot** installed and in the system path. If not, extension will tell user **Dot** is not installed.
* Open a terraform project in vscode workspace.
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: visualize'.
* A graph will be shown in VS Code representing either a configuration or execution plan.
## Visualize (cloudshell)
* popup an message dialog telling user that this feature is only available in integrated terminal.

## Push (local)
* popup an message dialog telling user that this feature is only available when using cloud shell.

## Push (cloudshell)
* Push terraform related files onto the cloud.