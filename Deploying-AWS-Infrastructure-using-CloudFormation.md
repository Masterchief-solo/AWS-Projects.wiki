### Create a DynamoDB Table

Note: You can deploy resources using CloudFormation templates.
  * JSON
  * YAML

Step 1: Open up the CloudFormation console
  * Select Create Stack
  * Select with new resources standard

![cf1](https://user-images.githubusercontent.com/90234449/181281112-97ab4055-f968-439a-8417-f8f65abcb96c.png)

Step 2: Create stack
  * Choose your Template option. In this case, I am choosing Template is ready
  * Specify the template source
    - Upload a template file
    - Choose your yaml or json file template

![cf2](https://user-images.githubusercontent.com/90234449/181284017-ad55b463-f848-4def-843d-2064b21b0036.png)

  * Specify the stack details
    - Choose your stack name
    - Verify that parameters are correct (should match what was in the yaml file)
    - Click next

![cf3](https://user-images.githubusercontent.com/90234449/181284848-91614b4c-6c6c-4ad9-9f8d-e5f2658e087e.png)

Step 3: Review all settings
  * You can choose other permissions and advanced options according to your use case
  * If everything looks correct, select Create stack
