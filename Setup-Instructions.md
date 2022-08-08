# Create workspace

Do this by hand, as CLI Driven

<img width="845" alt="image" src="https://user-images.githubusercontent.com/1116529/182824120-d485a5f2-7d92-4ff1-85d0-c8bb4eb2fa76.png">

<img width="955" alt="image" src="https://user-images.githubusercontent.com/1116529/182824276-28ff035f-ea31-4775-8a6c-ce259cfb3f02.png">


# Clone repo and TF Init
(In my case, I don't need to make any changes, e.g. creating a tfvars file, as I'm using the defaults. Other people will need to)

```
✔ strawb@HashiBook ~/git_src/github.com/hashi-strawb/demo-tfcb-drift [main|✔]
$ terraform init

Initializing Terraform Cloud...

Initializing provider plugins...
- Finding latest version of hashicorp/tfe...
- Installing hashicorp/tfe v0.35.0...
- Installed hashicorp/tfe v0.35.0 (signed by HashiCorp)

Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform Cloud has been successfully initialized!

You may now begin working with Terraform Cloud. Try running "terraform plan" to
see any changes that are required for your infrastructure.

If you ever set or change modules or Terraform Settings, run "terraform init"
again to reinitialize your working directory.
```



# Terraform Import

```
✔ strawb@HashiBook ~/git_src/github.com/hashi-strawb/demo-tfcb-drift [main|✔]
$ terraform import tfe_workspace.this hashi_strawb_demo/demo-tfcb-drift

Import successful!

The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.

Releasing state lock. This may take a few moments...
```


# Switch repo to be VCS backed
<img width="1028" alt="image" src="https://user-images.githubusercontent.com/1116529/182824649-186925ac-b828-41b9-a3e9-f44fe863cf97.png">


# Give it some TFC creds

<img width="1208" alt="image" src="https://user-images.githubusercontent.com/1116529/182824711-fa0cdefd-2e55-4d65-8c8c-d016409478ed.png">

In this case, I'm using a Variable Set, with the `TFE_TOKEN` set to the team token for a team that has the "Manage Workspaces" permission.




# (Optional) Setup notifications

Slack in my case

<img width="824" alt="image" src="https://user-images.githubusercontent.com/1116529/182824921-346e6185-a8f9-44ec-b99b-b91f0cf048c0.png">



# Start a new run
<img width="667" alt="image" src="https://user-images.githubusercontent.com/1116529/182825012-e7fa0850-b6ef-4d97-b620-5cce37358e82.png">


And in this case, because I didn't define any tags, it's going to add them...

<img width="1219" alt="image" src="https://user-images.githubusercontent.com/1116529/182825089-1ce74932-a89f-480e-b173-2d4d463660dd.png">


# Modify the workspace

In my case, by adding a tag by hand

<img width="300" alt="image" src="https://user-images.githubusercontent.com/1116529/182825226-d1421406-ef9a-4912-aa08-10fc3d8fad00.png">


# Enable Drift Detection

<img width="759" alt="image" src="https://user-images.githubusercontent.com/1116529/182824766-1b5a4264-2ae2-4f00-8fb1-a2cb861b2f7d.png">

And now we're good. We just wait for Drift Detection to kick in.

Doing this step last means that the workspace is marked for DD ASAP, rather than waiting 24h