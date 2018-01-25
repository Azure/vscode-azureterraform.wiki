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
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: init'.
* Will run `terraform init` in the current workspace folder.
### Validate
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: validate'.
* Will run `terraform validate` in the current workspace folder.
* If there is syntax errors in the current terraform project, they will be shown as the command result
### Plan
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: plan'.
* Will run `terraform plan` in the current workspace folder.
* The command will show what actions are necessary to achieve the desired state specified in the configuration files.
### Apply
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: apply'.
* Will run `terraform apply` in the current workspace folder.
* Will apply the changes required to reach the desired state of the configuration.
### Refresh
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: refresh'.
* Will run `terraform refresh` in the current workspace folder.
* Will reconcile the state Terraform knows about (via its state file) with the real-world infrastructure.
### Destroy
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: destroy'.
* Will run `terraform destroy` in the current workspace folder.
* Will destroy the Terraform-managed infrastructure.
## Basic Command (cloudshell)

### Init
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: init'.
* Will run `terraform init` in the current working directory.
### Validate
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: validate'.
* Will run `terraform validate` in the current working directory.
* If there is syntax errors in the current terraform project, they will be shown as the command result
### Plan
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: plan'.
* Will run `terraform plan` in the current working directory.
* The command will show what actions are necessary to achieve the desired state specified in the configuration files.
### Apply
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: apply'.
* Will run `terraform apply` in the current working directory.
* Will apply the changes required to reach the desired state of the configuration.
### Refresh
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: refresh'.
* Will run `terraform refresh` in the current working directory.
* Will reconcile the state Terraform knows about (via its state file) with the real-world infrastructure.
### Destroy
* Click 'F1' to open the Command Palette.
* Select 'Terraform Azure: destroy'.
* Will run `terraform destroy` in the current working directory.
* Will destroy the Terraform-managed infrastructure.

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
* Popup an message dialog telling user that this feature is only available in integrated terminal.

## Push (local)
* Popup an message dialog telling user that this feature is only available when using cloud shell.

## Push (cloudshell)
* Push terraform related files onto the cloud.