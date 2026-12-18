# use cases
- backup and storage
- disaster recovery
- archive
- hybrid cloud storage
- application hosting
- media hosting
- data lakes & big data analytics
- software delivery
- static website
# buckets
- store objects (files)
- defined at the region level
- naming:
	- shared global namespace
	- account regional namespace
- name constraints:
	- no uppercase, no underscore
	- not an IP
	- must start with lowercase letter or number
	- must NOT start with the prefix xn--
	- must NOT end with the suffix -s3alias
# objects
- objects (files) have a Key
- key = full path:
	- s3://my-bucket/my_file.txt
	- s3://my-bucket/my_folder1/another_folder/my_file.txt
- ==> prefix + object name
- no concept of "directories" within buckets
- object values = content of the body
	- max size = 50TB
	- if size > 5GBB, ===> must use "multi-part upload"
- metadata
- tags
- version ID (if versioning is enabled)

# security
## user-based
- IAM Policies - which API calls should be allowed for a specific user from IAM
## resource-based
- Bucket Policies - bucket wide rules from the S3 console - allow cross account
- Object Access Control List (ACL) - finer grain (can be disabled)
- Bucket Access Control List (ACL) - less common (can be disabled)

## note:
an IAM principal can access an S3 object if
- The user IAM permissions ALLOW it OR the resource policy ALLOWS it
- AND there's no explicit DENY
## encryption
encrypt objects in S3 using encryption keys

# s3 bucket policies
- JSON based policies
	- Resources: buckets and objects
	- Effect: Allow / Deny
	- Action: Set of API to Allow or Deny
	- Principal: The account or user to apply the policy to
- Use S3 bucket for policy to:
	- Grant public access to the bucket
	- Force objects to be encrypted at upload
	- Grant access to another account (cross account)
![[Pasted image 20261218143125.png|362]]![[Pasted image 20261218143152.png|460]]
![[Pasted image 20261218143220.png]]
![[Pasted image 20261218143239.png]]
![[Pasted image 20261218143330.png]]

# versioning
- enabled at the bucket level
- same key overwrite will change the "version": 1,2,3...
- it is best practice to version your buckets
	- protect against unintended deletes (ability to restore a version)
	- easy roll back to previous version
- notes:
	- any file that is not versioned prior to enabling versioning will have version "null"
	- suspending versioning does not delete the previous versions
	- 