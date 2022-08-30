## Initialization
* Repository version management feature is mostly provided for some cases which need to distinguish versions in one project's different life cycles, such as live api, testing api, developing api...
When you create a new repository it is normally has no versions, if you want to use this feature, you need to do the initialization operation first
* Press the setting button, select the `version` tab, and then press the `initialize version` button, it will create the first master version, this progress can not be rollback
<img width="626" alt="image" src="https://user-images.githubusercontent.com/13103261/187334197-f0760eb8-bd5c-43e6-ae3c-825a6d5d1a0a.png">

## Create Version
* When you start to use version, you can create a new version from settings page, or you can also create the new version through our openAPI.
* Enter the settings page, press the `create a new version` page, input the new version's name, and select the target version. After you submit your info, we will create a new version for you, and also copy all the interfaces schema data except the scene data from target version.
<img width="569" alt="image" src="https://user-images.githubusercontent.com/13103261/186889533-81386565-d32b-46e3-b29d-f8cbfa42690d.png">

## Delete Version
* Press the `trash` button can delete a version, the master version will not allowed to delete, if you want to delete the master version, you need to delete the whole repository.
* Remember that the delete operation is very dangerous, so it need your second confirm.Once you delete the current view version, it will reload the page. 
<img width="516" alt="image" src="https://user-images.githubusercontent.com/13103261/186890089-89483880-a686-4e5e-84c4-9bcc43a405f2.png">

## Switch Version
* It is very easy to switch the version, just select the names in the version operation zone, if a repository has never done the initialization step, you will not see this.
<img width="555" alt="image" src="https://user-images.githubusercontent.com/13103261/186890511-8014bcab-1b9b-41e2-b4bc-7adb4bfe9c8a.png">

## View Version
* All the operations is the same as the none version's repository, except these below operations
1. Mock data with version
The mock url and scene mock server need to add `__ver` parameters to get the corresponding version mock data, such as http://rapserver/api/app/mock/160/get/api/a/example/1659437610190?__ver=2
<img width="281" alt="image" src="https://user-images.githubusercontent.com/13103261/186890963-eeb81f4b-0b3c-4f3d-9409-bc52b7426eff.png">

2. Move/Copy module to target version
You need to select the target version, when the repository has multiple versions
<img width="612" alt="image" src="https://user-images.githubusercontent.com/13103261/186891400-badd3e33-a698-4b20-82cd-89ef45e41424.png">

3. Move/Copy interface to target version
You also need to select the target version in this case
<img width="565" alt="image" src="https://user-images.githubusercontent.com/13103261/186891443-e460edd3-b440-4db6-aacc-94591cd5a20b.png">

4. Rapper with version
Only rapper v3.0.0+ support generate version code

<img width="942" alt="image" src="https://user-images.githubusercontent.com/13103261/187159411-c0b01b3f-6e2c-4fdc-b2a1-78637226946e.png">


5.import and export with version
import and export a repository in a version, it will notice you to add the versionId params in the link

<img width="618" alt="image" src="https://user-images.githubusercontent.com/13103261/187115989-e840ff28-f85c-4d80-a9ea-c84c46d7d319.png">

## Diff Version(coming soon...)