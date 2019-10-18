AWS Commands

List all instances across all regions:

for region in `aws ec2 describe-regions --region us-east-1 --output text | cut -d . -f2`;  do      echo -e "\nListing Instances in region:'$region'...";       aws ec2 describe-instances --region $region;  done
