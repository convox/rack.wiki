The rack is configured to get the recent recommended image from SSM, as we did running manually the update.

***

* Ensure your `aws` CLI is properly configured with credentials for an active AWS account
* Run `go run provider/aws/cmd/regions/main.go` in the rack directory
* Copy the output into the Mappings section of `provider/aws/formation/rack.json` making sure to remove the final comma on the last line