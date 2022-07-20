# Summary
Based off how [official node docker image](https://hub.docker.com/_/node) (and others) does their tagging:

`${VERSION}-${SUBSET}${SUBSET_VERSION}`

Where SUBSET and SUBSET_VERSION are optional. This is best illustrated with some examples:

    node:18-alpine3.15
    node:16-buster
    node:lts-gallium
    node:current-alpine3.16
---
BitOps uses the image pattern;

`${BTIOPS_VERSION}-${PLUGIN_OR_PLUGIN_AGGREGATE}${PLUGIN_OR_PLUGIN_AGGREGATE_VERSION}`

Some examples:

    bitops:2.0.0
    bitops:2.0.0-terraform1.2
    bitops:2.0.0-kitchensink
    bitops:2.0.0-kitchensink3.1





# Official Images

| Image Name | PreInstalled Tools| DockerHub Link | Docker latest image name | Supported Cloud provider | 
|-|-|-|-|-|
| kitchensink| Terraform <br/> Cloudformation <br/> Ansible <br/> Helm <br/> Kubectl <br/> AWS CLI| | bitovi/bitops:2.0.0-kitchensink | AWS |
| | | | | |
| a-terraform | Terraform <br/> AWS CLI | | bitovi/bitops:2.0.0-a-terraform | AWS |
| a-ansible   | Ansible <br/> AWS CLI | | bitovi/bitops:2.0.0-a-ansible | AWS |
| a-helm      | Helm <br/> Terraform <br/> AWS CLI | | bitovi/bitops:2.0.0-a-helm | AWS |
| | | | | |
| base <TBD> | BitOps source | | bitovi/bitops:2.0.0-base | - | 
