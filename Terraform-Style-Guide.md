# Terraform Style Guide 


## Project Structure - Documentation of our our opinionated approach on how to Terraform

### Table of Contents
1. [TLDR](#tldr)
2. [Overview](#overview)
3. [Basic Usage](#basic-usage-of-the-terraform-reference-repo)
4. [Conventions for Variable Names and the use of locals](#conventions-for-variable-names-and-the-use-of-locals)
5. [Data Sources]()
6. [Resource Names](#conventions-for-terraform-resources-names)
7. [Argument Names](#conventions-for-argument-names)
8. [Variable Names](#conventions-for-variable-names)
9. [GitHub Pull Request and Deployment Steps](#merge-and-deployment-steps)

### TLDR

- We used Charity Major model for a [control repo as our starting point](https://charity.wtf/2016/03/30/terraform-vpc-and-why-you-want-a-tfstate-file-per-env/)  
- We are trying to adhere to the [12 factor app](https://12factor.net/) 
- Environment specific .tf files and variables go in the `env-` directories 

- We (as of yet) haven't used the "base" env

- Spines and Spikes 
Fundamental resources, for example Hosted Zones and VPC go into a "spine" repo, and applications deployments that use the resources in the spine are deployed in the "spike"


And yes... "Spine" and "Spikes" were inspired by @tfhartmann watching far to much children's television recently 
 ![Figure 1-1](http://vignette3.wikia.nocookie.net/peppapig/images/3/3f/Mr._Dinosaur_ID.png/revision/latest?cb=20160319185051 "Grrr Dino!")
 

### Overview 

We designed our Terraform design patterns based around the "control repo" pattern described by [Charity Majors](https://charity.wtf/2016/03/30/terraform-vpc-and-why-you-want-a-tfstate-file-per-env/) but have modified it slightly to enable collaborators to work on services and applications that may use the core infrastructure, but don't necessarily need to be coded along side it.   For example to deploy or manage a particular application you may need use a particular set of networks and resources within a given VPC, but don't necessarily need to *manage* the networks.  To address this, we came up with concept of a "spine" where resources such as VPC, DNS, Public Networks, Private Networks, and core services live, and "Spikes", complementary repos that use or reference the Spines infrastructure but can deploy and redeploy the application independently of the Spine.  This is accomplished through the use of Terraform data sources, and the magic of Terraform shared state. 


We are following a pretty standard multi tier pattern where we have an infrastructure repo with 3 tiers - dev, stage, and production, i.e [FitnessKeeper/terraform-runkeeper](FitnessKeeper/terraform-runkeeper). We use that control repo to build VPC, ECS Clusters, DNS Zones, and other resources that can be presented as a platform for use by services.  

Services, are created using atomic control repos, using the [FitnessKeeper/terraform-reference](FitnessKeeper/terraform-reference) repo as a skeleton, we have distinct state files for each of the tiers. In this way, we can make changes to the state of a service living atop our infrastructure, without having to push changes to the underlying resources.

#### Basic usage of the terraform-reference repo.

- Clone the repo `git clone https://github.com/FitnessKeeper/terraform-reference`
- Edit .env in the root of the repo, in particular make sure you add a TF_PROJECT_NAME
- Initialize variables.tf, this only needs to be done once, when the repo is created run `./init-variables.tf.sh`
-  Remove the old origin `git remote rm origin`
-  Add your new repo `git remote add origin https://github.com/FitnessKeeper/terraform-reference.git`
- Commit your changes
- `git push -u origin master`
- Edit variables.tf to reflect your new service



#### To use an environment in the control repo
- `cd` into the base dir for the env you want to work on
  - `cd terraform-<service>/env-development/`
- `./init.sh` # to initialize your environment
- `terraform get` # to load your modules
- `terraform plan -var-file=development.tfvars` # manage all the things!



##### A word about the "Base env" Charity described the base env as 

>“Base” has a few resources that don’t correspond to any environment — s3 buckets, certain IAM roles and policies, the root route53 zone

In our enviroment we haven't yet found uses for the base env however, and by in large it exists for completeness. 

### The magic of `"${var.env}"` and `"{$var.stack}"`

Nearly all of our TF code relies heavily on both the `${var.env}` and `"${var.stack}"` variables.  We  use `stack` to differentiate different code bases separated by repos, for example, in FitnessKeeper/terraform-runkeeper we set the `stack` to `rk` and in the slack lunchbot Spine, we set the stack to `lunchbot`
- `"${var.stack}"` is defined globally in variables.tf 
- `${var.env}` is defined in the `env-<enviroment>/<enviroment>.tfvars` files 

### Conventions for Variable Names and the use of locals

Use a local when :

In the "normal cases" as described in the docs https://www.terraform.io/docs/configuration/locals.html - calling a function and so on

OR when referencing a datasource and the attribute requires some level of indexing into an array or hash, or some other operation that I can't think of.

In addition as a best practice try to keep the names of variables and resources within about a 20 character limit.


### Conventions for data source

Place data sources where at all possible at the top of main.tf, or at the top of a resource specific tf file. For example, you might call a data source specific to consul in consul.tf, you should put that data source at the top of that file. If the data source gets used by multiple resources, place it in main.tf

### Conventions for Terraform resources names

Terraform resource names should use underscores when use underscores when declaring a new resource.  Please note, this is somewhat different then the *name* argument on specific resources, which need to be unique and human readable. in the below example, note that the resource name *consul_cluster* uses underscores, whereas the name *argument* uses a different convention. See below for the convention used on argument names.   

```terraform
resource "aws_alb" "consul_cluster" {
  name            = "tf-consul-cluster-${var.env}"
}
```
 
### Conventions for *argument* names

For resources that have a name argument that can be passed. ([For example AWS ALB)](https://www.terraform.io/docs/providers/aws/r/alb.html#name) These values need to be unique, and human readable. Where possible, use use hyphens and camelCase combined with unique variables for argument like *name*. We do this because we may need to create multiple resources under a single AWS account.  The below example allows us to re-use the same block of code in dev, stage, and prod. 

```terraform
resource "aws_alb" "consul_cluster" {
  name            = "tf-consul-cluster-${var.env}"
}
```


Here we describe the conventions for parameter names 

### Conventions for Variable names

Here we describe the conventions for variable names 


### Use of env

### Use of modules

We use, and publish modules heavily, where ever possible we should attempt to encapsulate and version code that is shared across multiple repos in modules. 

If creating a new module, see https://www.terraform.io/docs/registry/modules/publish.html regarding naming of the module:

```
Repository name. The repository name must be terraform-PROVIDER-NAME where PROVIDER is the primary provider to associate with the module and NAME is a unique name for the module. The name may contain hyphens. Example: terraform-aws-consul or terraform-google-vault.
```

Modules should be broken out into separate repositories, versioned [semantically](https://semver.org/), and the version declared explicitly for each environment. For example, a module declaration in `env-development/ecs.tf` might look like this:

```terraform
module "infra-svc-pub" {
  source                      = "github.com/terraform-community-modules/tf_aws_ecs?ref=v5.1.0"
  ami                         = "${var.infra_svc_pub_ami}"
  name                        = "${var.stack}-${var.env}-infra-svc-pub"
  servers                     = "${var.cluster_size_infra_svc_pub}"
  instance_type               = "${var.instance_type_infra_svc_pub}"
  docker_storage_size         = "${var.docker_storage_size_infra_svc}"
  subnet_id                   = "${module.vpc.public_subnets}"
  allowed_cidr_blocks         = "${concat("${var.public_cidrs}", "${var.private_cidrs}")}"
  vpc_id                      = "${module.vpc.vpc_id}"
  key_name                    = "${var.aws_key_name}"
  dockerhub_token             = "${var.rk_devops_dockerhub_token}"
  dockerhub_email             = "${var.rk_devops_dockerhub_email}"
  additional_user_data_script = "${data.template_file.ecs_consul_agent_json.rendered}"
  region                      = "${data.aws_region.current.name}"
  iam_path                    = "/tf/${data.aws_region.current.name}/"
}
```

In this way, different environments/tiers can make use of different versions of the same module without affecting each other or other declarations of the same module within any given environment. 

Note, when developing on the submodule, use a feature branch of the submodule and use the module source of `ref=<feature branch name>` in the dev environment for testing. This way the versioned release process of the submodule is not blocked by the ongoing development if another change needs to be pushed through the submodule. Because the `<feature branch name>` will be in the terraform module source url, make sure to use safe characters - ie, use `_` not `/` notation. When development is done, release a new semantic version of the submodule and use that new version number in dev again.

### Remote State

We use the Terraform S3 remote state backend for all of our repos, the terraform configuration for state is initialize via the repo init scripts. 

### Naming of GitHub repos

GitHub repos should be named `terraform-<${var.stack}>` For example

- terraform-runkeeper
- terraform-lunchbot
- terraform-smartling
- terraform-aciscs-services

### handling of secrets - now and in future 
#### Current State 
#### Consul / Vault 
### parameter defaults 
### use of arrays and count as a pattern 
### Data Source and Shared state 

Wherever possible we attempt to use [Terraform data sources](https://www.terraform.io/docs/configuration/data-sources.html) for [AWS](https://www.terraform.io/docs/providers/aws/index.html) 

Using data sources allows for a looser coupling of the code bases. Whereas reading the remote state of the Spine repo from a Spike adds additional consideration.  For example, if a Spine is deployed using Terraform version 0.9.0 and the Spine is deployed using 0.9.3, if the Spike uses only native TF datasources, the particular *version* of Terraform used by the Spine isn't a consideration, since the datasources query the particular AWS API's directly.  

However, the datasources often do not expose as much information back to Terraform when compared to reading the remote state.  Both options are valid, but come with tradeoffs.  



## HCL / Terraform Style 

Some notes/thoughts on items to review and include in the doc:
HCL Style Guide:
https://github.com/hashicorp/hcl/blob/master/README.md#syntax
Other reference style guide:
https://github.com/bsnape/terraform-style-guide

## Merge and Deployment Steps

We are endeavoring to use CircleCI to push infrastructure changes. We use the master branch as our acceptance branch for, and use the convention `*-release` as release branches for infrastructure. We have a two phased process to add changes to our spine and spikes.  First Changes are merged into master with a "Squash and Merge" - i.e. a rebase that squash commits. Secondly, we then open a PR and preform a **Merge Commit** into our release branches. **Whenever possible** work out of a feature branch. 

To Merge into master: 

* [Create a Pull Request](https://help.github.com/articles/creating-a-pull-request/) e.g on master.  Click Pull request.  
* Compare master to branch.  Enter good comment.  
* Add reviewer(s) for code review.  
* Approve pull request.  
  * Merge Pull Request drop down - Pick *Squash and Merge*.  
* Confirm squash merge.  
* Delete branch.  

Merging to a release branch: 

* [Create a Pull Request](https://help.github.com/articles/creating-a-pull-request/)  
* Base production-release compare to master.  
* Merge Pull Request drop down - Create from merge.  
* Confirm merge.    
* Check CircleCI for results.  
  
TODO:  
    Examine Github tags.  