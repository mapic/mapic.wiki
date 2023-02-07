## Step 1: Increase disk size in AWS Console
<img width="1201" alt="Screenshot 2023-02-07 at 13 24 41" src="https://user-images.githubusercontent.com/2197944/217156447-349b4a58-5eb0-4f4a-b928-736c37039968.png">
<img width="884" alt="Screenshot 2023-02-07 at 13 24 15" src="https://user-images.githubusercontent.com/2197944/217156439-e80f4db2-4667-48f4-a786-1b5a0bbf2b4a.png">


## Step 2: Expand disk on Linux
Then expand the disk on Linux: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html

```bash

# grow disk partition to new size
sudo growpart /dev/nvme0n1 1

# resize disk
sudo resize2fs /dev/nvme0n1p1

# check that disk has correct size
df -hT
```