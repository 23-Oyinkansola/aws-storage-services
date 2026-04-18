I created S3 bucket named aws-storage-assignment
-Uploaded a file to the bucket via AWS console
-Retrived and delete file from bucket
-Disable Block public Access on the bucket
-Applied a bucket policy to allow public read access
-Uploaded an HTML file to the bucket
-Enable static website hosting
-Hosted a frontend mentee's HTM file as a live website

-Command Used for AWS CLI and their results
1.List all buckets
command :aws s3 ls
Result:Showed all my s3 buckets
2.Create a bucket
command:aws s3 mb s3://oyinkansola-cli-test
Result:Bucket created Successfully
3.Upload a file
command:aws s3 cp index[1].html s3://oyinkansola-cli-test/
Result:File uploaded to bucket
4.List objects in bucket
command:aws s3 ls s3://oyinkansola-cli-test/
Result:index[1].html showing inside the bucket
5.Delete a file
command:aws s3 rm s3://oyinkansola-cli-test/index[1].html
Result:File deleted from the bucket

#Name of the Frontend Mentee
-Akan-Inyene-Edet
