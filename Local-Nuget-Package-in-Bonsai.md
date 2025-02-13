Sometimes, you might want to try the bleeding edge version of a bonsai library that is not yet released on Nuget but you dont want to have to compile the package yourself and link against Bonsai. If the package repo automatically builds Nuget Packages, e.g. like [OpenEphys.Onix1](https://github.com/open-ephys/bonsai-onix1/actions/) can download those and create a local Nuget package source to try them out! Herse how:

1. Download the Nuget package you want to try. For example, in [OpenEphys.Onix1](https://github.com/open-ephys/bonsai-onix1/actions/), you can click on a run and download the Nuget Packages in the "Artifacts" section

![image](https://github.com/user-attachments/assets/2e9116f3-66bb-4232-821a-0d4abe973f8f)

2. Open Bonsai and click on Manage Packages:

![image](https://github.com/user-attachments/assets/ebffa56a-600a-42f6-bc30-af58ff1026f5)

3. Click the Gear Icon in the package manager

![image](https://github.com/user-attachments/assets/b2d64d85-a82b-4414-846e-262913799ea3)

4. Click the Plus icon to add a new package source:
