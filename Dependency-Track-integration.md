EMBA is able to automatically upload the generated SBOM to your Dependeny Track instance.

To be able to use the Dependency Track API a API key and special permissions are needed. The following screenshot shows how to create a new Team with an API key and the needed permissions:
![image](https://github.com/user-attachments/assets/9c285ea6-0051-4265-bbd0-b0ee00ef378f)

Afterwards it should be possible to upload an SBOM via the API:

```
curl -X "POST" "http://<DEPENDENCY_TRACK_HOST_IP>/api/v1/bom" \
    -H 'Content-Type: multipart/form-data' \
    -H "X-Api-Key: <DEPENDENCY_TRACK_API_KEY>" \
    -F "autoCreate=true" \
    -F "projectName=testproject" \
    -F "bom=@/Path/to/your/CycloneDX-SBOM.json" 
```