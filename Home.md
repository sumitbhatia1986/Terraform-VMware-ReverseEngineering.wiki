# Importing of a resource with Terraform

The import logic described here suits majority of the workloads in a VMware environment.Below is the sample model of how the model looks like for VMware import.

![image](https://user-images.githubusercontent.com/48047329/236046357-e3eb1f21-8d6e-4f48-9cd2-e3c6b8edbc46.png)


Here in this model, we are presenting just the VM name and vCenter details to a python script called as “Import Script”. This script is at the heart of this model and playing key role. This script can be written in any language and fetching the desired parameter values from vCenter MOB. Script has prebuilt logic where it collects data automatically and in desired format via REST calls through vCenter object browser. Data collected is point in time and accurate representation of VM objects as present in the vCenter database. Output of this script can be a file in HCL (HashiCorp command language) or in JSON format which acts as a config file for further imports we want to do in Terraform.

There can be several use cases around the import script to facilitate the usage of config file for import into terraform. Sample use cases are mentioned below for reference.

•	Output config file from this import script can be use for manual consumption by the IT administrators. They may in-turn doing this to allow and enable DevOps way of handling an application via Terraform.
•	Output config file from import script can be submitted as a check-in to a DevOps or Git Hub repository for direct end user consumption. Of course, DevOps repository can be liked with Terraform where further operation can be handled via that same source repository for further VM management workflow.
•	Another sample use case could be feeding the output of import script to a DevOps pipeline directly where it is consumed for further automated import of desired resource and further allowing automated configuration management via DevOps system.


Running "import_script.py" should give output in main.tf.json file. This is the configuration file.

For successful import, we need place the fully populated desired configuration file as explained earlier in this chapter in desired location.
Below screenshot is the representation of config file “main.tf.json” present in folder named as “import”.

![image](https://user-images.githubusercontent.com/48047329/236047160-fde2a7b8-4a52-42ad-bf13-c467c7f6770f.png)

Sample command for Terraform import of a VMware VM is mentioned below

`terraform import vsphere_virtual_machine.<ConfigFileResourceName>  /<Cluster>/vm/<VMName>`

If configuration file is properly populated, it would result into successful import. Sample output of successful import. Here in below example

![image](https://user-images.githubusercontent.com/48047329/236047553-634dce7f-85da-48b0-8cf5-9453ae2a5983.png)

After a successful import into terraform, below is the additional file that gets created. This is the state file that terraform maintains for its record. This is the file against which our configuration file is differentiated when there are changes to be applied on the destination platform.

![image](https://user-images.githubusercontent.com/48047329/236047609-572497ad-2b27-4e75-a673-76a44eadf7f7.png)

After successful import we should initialize terraform with “terraform init” command.

![image](https://user-images.githubusercontent.com/48047329/236047667-cf2b3897-13e1-422e-bad4-ba44a2fcc0a9.png)


# Validating successful import.

After a successful import, it is important to validate if it is correct import or not. We define a successful import when we run “terraform plan”, it should suggest no modification to our infrastructure. Because if “terraform plan” suggests modification, meaning there are certain parameters missed in the config file whose values are not fetched and terraform has assumed the default value in the configuration file. If there are changes suggested by Terraform and is applied on the platform, then it would bring the changes to the resource which may not be desired. Therefore, successful import relies on clean config file which reflects the accurate, point in time state of a resource. To get to the stage of a clean config file, IT administrators might have to spend iterations when building logic of fetching the values of desired parameters. Config file generation is to be tested for variety of resources and complex configuration.

Now let us run “terraform plan” for the sample VMware import we just performed. 

![image](https://user-images.githubusercontent.com/48047329/236047895-b68d4cea-603b-42d6-88d4-7515c9f0cf48.png)

As you can see, our import is clean because “terraform plan” suggested no changes to the infrastructure. With our development of “import script” we were able to identify and define the required parameters that suits most of the VM workloads deployed in our environment. Any IT administrator should be able to use the same reverse engineering concept to define a config file, create or modify the “custom import” script to fetch required parameters for a successful import that matches the VM deployments in their own environment.

