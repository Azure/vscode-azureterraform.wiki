# Basic
* Get the extension's newest daily build from: https://vscjavaci.cloudapp.net/job/vscode_terraform/job/vscode_terraform_daily/
* Can install successfully.
* Icon, extension name, publisher, version is correct.
* Can see changelogs in extension information page
* Have Azure Account as the extension dependency in extension information page.

# Features
**Prerequisite:** To test extension features, we need to have a terraform project.  
_If you don't have one, find it from: https://github.com/terraform-providers/terraform-provider-azurerm/tree/master/examples_

## Basic Command (local)
**Prerequisite:** Running basic command locally requires users have terraform binary in the system path.  See [Running Terraform from Azure CLI](https://www.terraform.io/docs/providers/azurerm/authenticating_via_azure_cli.html) for instructions on SPN setup.

**NOTE:** On Windows press `F1` to **open Command Palette**.  On Mac, press &#8984;`+SHIFT+P` to **open Command Palette.**
### Init
* Open the Command Palette.
* Select 'Terraform Azure: init'.
* Will run `terraform init` in the current workspace folder.

### Validate
* Open the Command Palette.
* Select 'Terraform Azure: validate'.
* Will run `terraform validate` in the current workspace folder.
* If there is syntax errors in the current terraform project, they will be shown as the command result.

### Plan
* Open the Command Palette.
* Select 'Terraform Azure: plan'.
* Will run `terraform plan` in the current workspace folder.
* The command will show what actions are necessary to achieve the desired state specified in the configuration files.

### Apply
* Open the Command Palette.
* Select 'Terraform Azure: apply'.
* Will run `terraform apply` in the current workspace folder.
* Will apply the changes required to reach the desired state of the configuration.

### Refresh
* Open the Command Palette.
* Select 'Terraform Azure: refresh'.
* Will run `terraform refresh` in the current workspace folder.
* Will reconcile the state Terraform knows about (via its state file) with the real-world infrastructure.

### Destroy
* Open the Command Palette.
* Select 'Terraform Azure: destroy'.
* Will run `terraform destroy` in the current workspace folder.
* Will destroy the Terraform-managed infrastructure.

## Basic Command (cloudshell)

### Init
* Open the Command Palette.
* Select 'Terraform Azure: init'.
* Will run `terraform init` in the current working directory.

### Validate
* Open the Command Palette.
* Select 'Terraform Azure: validate'.
* Will run `terraform validate` in the current working directory.
* If there is syntax errors in the current terraform project, they will be shown as the command result.

### Plan
* Open the Command Palette.
* Select 'Terraform Azure: plan'.
* Will run `terraform plan` in the current working directory.
* The command will show what actions are necessary to achieve the desired state specified in the configuration files.

### Apply
* Open the Command Palette.
* Select 'Terraform Azure: apply'.
* Will run `terraform apply` in the current working directory.
* Will apply the changes required to reach the desired state of the configuration.

### Refresh
* Open the Command Palette.
* Select 'Terraform Azure: refresh'.
* Will run `terraform refresh` in the current working directory.
* Will reconcile the state Terraform knows about (via its state file) with the real-world infrastructure.

### Destroy
* Open the Command Palette.
* Select 'Terraform Azure: destroy'.
* Will run `terraform destroy` in the current working directory.
* Will destroy the Terraform-managed infrastructure.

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
* Push terraform project files onto the cloud. You can specify the file type you want to upload through extension settings. See [README.MD](https://github.com/Azure/vscode-terraform-azure#extension-settings) for details.