# Setup AWS rolling pipeline


First you need to ensure if aws is installed on the machine you use to roll

Then, set up following bash commands to run as regular as you need using `cron`:

This one gets all instances you have, finds and deletes one with the lest LaunchTime (sorts by LaunchTime, picks and deletes the one from first position).

$ aws ec2 terminate-instances --instance-id \
$(aws ec2 describe-instances --query \
'Reservations[].Instances[].[Tags[0].Value,InstanceId,PrivateIpAddress,LaunchTime]'\
 --output text | sort -k 3 | head -n 1 | awk '{print $2}')

the second command is your terraform command to apply the needed number of hosts in chosen dc:
$ terraform apply 