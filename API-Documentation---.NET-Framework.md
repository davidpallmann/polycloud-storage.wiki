# PolyCloud.Storage API - .NET Framework Documentation

# Overview
PolyCloud.Storage is a unified API for accessing cloud storage on multiple cloud platforms. The API provides basic operations for working with folders (buckets on AWS and GCP; containers on Azure) and files (objects on AWS and GCP; blobs on Azure). The API focuses on common operations available for the three cloud platforms; to get at features specific to only one platform, you'll need to write your own code.

# Classes

The primary classes in the PolyCloud.Storage namespace are Storage (an abstract class) and three derived classes for each cloud platform: AWSStorage, AzureStorage, and GCPStorage. 


## Connecting

To connect to a particular platform, call Storage.AWS, Storage.Azure, or Storage.GCP and pass in credentials. The credential arguments are different for each platform. Then call the Open method to open the connection. After performing storage operations, call Close to close the connection.

Example:

```
Storage storage = Storage.AWS(accessKey, secretKey, endpointName);
storage.Open();
List<CloudFolder> folders = storage.ListFolders();
...do something...
storage.Close();
```
### AWS

To connect to an AWS S3 account, call Storage.AWS, specifying access key, secretkey, and S3 region name, such as "us-east-1".

```
String accessKey = "BKIAIBVVWJCZIPZQM2ZA";
String secretKey = "vQlSUFBSLr5x3FvyccBJy5rcD3e93Ftwzic18gQH";
String endpoint = "us-east-1";

Storage storage = Storage.AWS(accessKey, secretKey, endpointName);    // Explicit authentication
```

Note that if your code will be running on EC2, you may specify null for access key and secret key; this will use implicit credentials based on the role assigned to your EC2 instance. This is an AWS security best practice, but if your code is not running on AWS (on your desktop PC for example) then you'll need to specify an access key and secret key.

```
Storage storage = Storage.AWS(endpointName);    // Implicit authentication on EC2
```

### Azure

To connect to an Azure Blob Storage account, call Storage.Azure, specifying account Id and account Key.

```
String accountId = "my-blob-account-name";
String accountKey = "Y7JTgm7B2g53t8MZ1N+GmuQ8d3aHyf0tGo5uglt7OIF3M2roaFiX6jPPI2mWmIOh/6suLEAMVXF5GPXPFl2nOQ==";

Storage storage = Storage.Azure(accountId, accountKey);
```
### Google CloudPlatform

To connect to a Google Cloud Platorm Storage account, call Storage.GCP, specifying the path to your downloaded JSON file and your project Id.

```
String jsonPath = @"C:\gcp-storage\helloworld-328219-ca4bb62a59c8.json";
String projectId = "918968012956";

Storage storage = Storage.GCP(jsonPath, projectId);
```



