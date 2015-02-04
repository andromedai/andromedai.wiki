1. Download the `key_ec2.pem` file Quinn has e-mailed to you into a folder.

2. Using your command prompt `cd` into the directory with `key_ec2.pem`

3. Type `chmod 400 key_ec2.pem` to give it the correct permissions before ssh.

4. Type in your command prompt `ssh -i key_ec2.pem ubuntu@54.84.89.109`

5. Type `cd workspace/andromedai` and you will be taken to the local repository. Make sure you have e-mailed
   `quinnliu@vt.edu` your Github id before you try to commit to the repository.