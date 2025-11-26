_EMBA_ is able to automatically upload the generated SBOM to your [dependency track](https://dependencytrack.org/) instance.

![image](https://github.com/user-attachments/assets/169ad591-2240-4054-861e-94dcfbbb5de2)

To be able to use the dependency track API a API key and special permissions are needed. The following screenshot shows how to create a new Team with an API key and the needed permissions:

![image](https://github.com/user-attachments/assets/208f8f5f-5a9e-4eb8-9ca7-eda8eddb36ba)

EMBA needs the following dependency track permissions:
* BOM_UPLOAD 
* PROJECT_CREATION_UPLOAD 
* VIEW_PORTFOLIO 

You can find further details about the API within the dependency track documentation [here](https://docs.dependencytrack.org/usage/cicd/).

Afterwards it should be possible to upload an SBOM via the API:

```
curl -X "POST" "http://<DEPENDENCY_TRACK_HOST_IP>/api/v1/bom" \
    -H 'Content-Type: multipart/form-data' \
    -H "X-Api-Key: <DEPENDENCY_TRACK_API_KEY>" \
    -F "autoCreate=true" \
    -F "projectName=testproject" \
    -F "bom=@/Path/to/your/CycloneDX-SBOM.json" 
```

The next step is to build a configuration file for _EMBA_. As there is a template file available, the easiest way is to copy this file and edit it afterwards:

```
cp config/dependencytrack.env.template config/dependencytrack.env 
```

In the new env file you need to adjust the following parameters:

```
DEPENDENCY_TRACK_HOST_IP="<insert your IP address>:8081"
DEPENDENCY_TRACK_API_KEY="<insert your API key>"
```

Afterwards _EMBA_ should be able to upload the generated SBOM to you dependency track instance.

To monitor the upload process it is needed to check the log file for the Q20 module or check the logs of the quest docker container:

![image](https://github.com/user-attachments/assets/2dac03f2-ca5b-43d2-99db-5f56bf8d5181)

![image](https://github.com/user-attachments/assets/161d9a5c-af17-4f82-8cea-ccdaab9cbda4)


Have phun