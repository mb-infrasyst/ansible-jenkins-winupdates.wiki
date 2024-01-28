### Welcome to the ansible-jenkins-winupdates wiki!

Introduction:<br>
This project outlines an approach to automate Windows Server updates using Ansible and Jenkins, executed on Ubuntu Server 20.04. It serves as a practical guide for setting up Ansible playbooks and integrating them with Jenkins pipelines. The focus is on automating update tasks for Windows Servers, ensuring efficiency and security. Key elements include managing Ansible configurations on Ubuntu Server 20.04, secure authentication with Kerberos, and leveraging Jenkins for continuous deployment. This guide is aimed at IT professionals seeking to enhance their automation capabilities in Windows environments, utilizing Ubuntu Server as the underlying OS.

> :lock: **Security Notice:** This documentation has been implemented in a production environment where security is paramount. To protect sensitive information, certain values from the images have been intentionally obscured or removed. Please ensure that you follow your organization's security protocols and best practices when implementing similar processes.


1. Listing Ansible Directory<br>
Description: This step shows the use of ls -l to display the contents of the Ansible folder, including playbook files and Ansible-related files and folders.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/f18287ff-619d-435d-874b-0ac2fdd70d21)

2. Checking Playbook Output for Windows Updates<br>
Description: Here, we use cat to view the output of the playbook, focusing on tasks related to installing Windows updates and performing a reboot.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/fd92666d-d26c-4dcf-98c1-25aae2acddab)

3. Viewing Group Variables<br>
Description: This step involves using `cat` to display the contents of the `group_vars` file, a key component in managing playbooks.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/82787264-e596-4a02-8120-b91e2d25f95c)

4. Inventory Files Overview<br>
Description: The use of `ls -l` to list the inventory files, providing a clear view of the available hosts and groups for Ansible.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/e1f6f2b8-2726-48b5-aeac-38b2f7ce1b1b)


5. Examining an Inventory File<br>
Description: Displaying the contents of one of the inventory files using `cat` to understand the structure and hosts defined.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/0270bf0b-58d5-4753-9925-abd8c3b5810c)

6. Prepare Windows server for ansible<br>
Description: Create a domain account in AD and add the account to the local Administrators group in the server, this way you do not have to grant high domain priviledges at domain level. Run the powershell script provided by Ansible to prepare the windows host.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/54ab17f0-b6f8-412f-a79c-290a4af9694b)

7. Kerberos Authentication with kinit<br>
Description: This step involves using the `kinit` command to authenticate to Kerberos, a critical step for secure communications.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/3e1bb044-af54-4fe4-ba3f-d52fc14a85ca)

8. Running an Ansible Play<br>
Description: Demonstrating the execution of an Ansible playbook, showcasing the command and its real-time output.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/5debbc47-839e-4ce1-9dfb-8cc5bc822c9d)

9. Jenkins Login for Ansible Management<br>
Description: This step shows the Jenkins login screen, a graphical interface used for managing Ansible plays using pipelines.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/3fc0fdf3-93bf-47a2-9acd-0bf53e13e887)
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/f08b8437-1d0d-4126-9837-7f4ee591457f)

10. Pipeline Configuration with Hidden Credentials<br>
Description: Displaying a pipeline configuration in Jenkins, highlighting how usernames and passwords are kept hidden or provided during runtime.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/22ea9d58-2427-4081-8568-904ed762b0cb)

11. Groovy Syntax in Pipeline Configuration<br>
Description: Showcasing a pipeline configuration in Jenkins using Groovy syntax, demonstrating the flexibility and power of Jenkins pipelines.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/ef949fe4-4134-4e71-918d-9de6a3f7324c)

12. Viewing Console Output in Jenkins<br>
Description: Displaying the console output in Jenkins, which is essential for troubleshooting and understanding the execution flow of pipelines.<br>
![image](https://github.com/mb-infrasyst/ansible-jenkins-winupdates/assets/45152194/b0cf5be9-2461-4c0c-91ae-687a7333eec4)

Conclusion:<br>
This project effectively demonstrated the automation of Windows Server updates using Ansible and Jenkins on Ubuntu Server 20.04. We covered essential processes, from setting up Ansible playbooks specifically for Windows updates to configuring Jenkins pipelines for streamlined automation. This integration, executed on Ubuntu Server 20.04, highlights an efficient method for updating Windows Servers, emphasizing the value of structured processes in modern DevOps. The project lays a practical foundation for further advancements in automating Windows environments within Cloud Engineering and DevOps fields, utilizing Ubuntu Server as the base operating system

