# Modification of the wizard's "host check" section

## Situation
Within the original wizard code I noticed some inconsistencies that could lead to confusion if monitoring both Windows and Linux based hosts.
* Modification of the Linux template would also apply to Windows based hosts deployed via this wizard.

![Crossed templates](https://github.com/SNapier/windows_ssh_enhanced/blob/main/wiki-files/wizard_template_chaos.PNG) 

## Resolution
* Created the xiwizard_windows_server_icmp template
* Changed the template for tcp to be xiwizard_windows_server_tcp
* Modified Host Check Stanza

![Modified Hostcheck Stanza](https://github.com/SNapier/windows_ssh_enhanced/blob/main/wiki-files/windows_ssh_modified_host_stanza.PNG)
