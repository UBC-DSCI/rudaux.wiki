1. First, let's install what we need:

    - Zip: `sudo yum install zip unzip`
        
    - Amazon cli: 
        ```bash 
        curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
        unzip awscliv2.zip
        sudo ./aws/install
        ```
     - Pip3: `yum –y install python3-pip`
     - Amazon boto3: `pip3 install boto3`
2. Configure the CLI: [This page](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html) might be helpful. 
3. Next, we need to save only the submitted work. I created a quick and dirty script here to do this:
     ```python
     import os
     import re
     PREFIX = "/tank/home/dsci100/"
     HOME = os.getenv('HOME') + "/"
     if not os.path.exists(HOME + "backup/"):
         os.mkdir(HOME + "backup/")
     for folder in os.listdir(PREFIX):
         if (re.match("tutorial[0-9]{2,}", folder) or
                 re.match("worksheet[0-9]{2,}", folder)):
             submitted_folder = PREFIX + folder + "/submitted/"
             backup_folder = HOME + "backup/" + folder + "/"
             if not os.path.exists(backup_folder):
                 os.mkdir(HOME + "backup/" + folder)
             os.system("cp -rf " + submitted_folder + " " + backup_folder)
     ```

3. Zip the backup folder (obs: change the name of the course and term): `zip -r stat-201-2020W2.zip backup`

4. Create the AWS vault. You can do this via console or using the command line 
     - OBS 1: make sure you are creating the vault in the Canada region (if you defined the Canada region in the configuration of CLI, it should be fine -- but check it!); 
     - OBS 2: change the term and course name of the command below (I suggest you store the vault name in an environment variable `VAULT` -- although I use the name we used for stat201, for convention)
     - OBS 3: I am assuming your client-id is saved in an environment variable `ACCOUNTID`
     ```bash
     aws glacier create-vault --account-id $ACCOUNTID --vault-name 2020W2-stat-201
     ``` 
5. Although we will use the multipart function of aws-cli, we will be using only one part. However, this part must cover the file size, which needs to be a power of 2. Find the power of 2 that is larger than your file size (obs: you can check the byte size of your file with `du -b`, e.g., `du -b stat-201-2020W2`.
     - For example, for stat-201:
     ```
     [centos@stat-201-instructor ~]$ du -b stat-201-2020W2.zip
     175852720       stat-201-2020W2.zip
     ```
     Therefore, we need to use 2 to the power of 28, which is 268435456 bytes.
     ```bash
     aws glacier initiate-multipart-upload --account-id $ACCOUNTID --archive-description "Backup files for stat-201-2020W2" --part-size 268435456 --vault-name $VAULT
     ```
6. The command above will return a json with `uploadId` and `location`. Copy the uploadId and store it in a environment variable:
     ```bash 
     UPLOADID="whatever_your_upload_id_is"
     ```
7. Now, upload the file. 
     - OBS1: Here we will use the actual file size, not the size you calculated in Step 5.
     - OBS2: Also, it starts counting from zero, so you actually need to use the filesize - 1. For stat-201 case, 175852720 - 1 = 175852719 
     ```
     aws glacier upload-multipart-part --upload-id $UPLOADID --body stat-201-2020W2 --range 'bytes 0-175852719/*' --account-id $ACCOUNTID --vault-name $VAULT
     ```
8. We need to obtain the hash for the file, as AWS wants to check the file was uploaded ok. We are going to use python this. Open python3
     ```python
     "from botocore.utils import calculate_tree_hash
     calculate_tree_hash(open("stat-201-2020W2.zip", "rb"))
     ```
     This command will return a tree hash, copy and store it in an environment variable $TREEHASH.
9. Finally, send the tree hash to AWS for confirmation. 
```bash
aws glacier complete-multipart-upload --checksum $TREEHASH --archive-size file_size --upload-id $UPLOADID --account-id - --vault-name $VAULT
```
10. You can check the status of the vault
```bash
aws glacier describe-vault --account-id $ACCOUNTID --vault-name $VAULT
```
but note that it might take up to 24 hours to update.


Useful resources: https://docs.aws.amazon.com/cli/latest/userguide/cli-services-glacier.html