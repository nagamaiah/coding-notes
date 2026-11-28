# Terraform

Provision infrastructure declaratively with Terraform.

## Quick reference
- Review `terraform plan` before applying changes.
- Protect remote state with access controls and locking.
- Pin provider versions and commit the dependency lock file.

## Notes

```sh
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

State can contain sensitive values: keep it in a secured remote backend, never commit it, and restrict access. Review a plan before apply and use modules for repeated infrastructure patterns.

## Documentation
- [https://developer.hashicorp.com/terraform/docs](https://developer.hashicorp.com/terraform/docs)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
