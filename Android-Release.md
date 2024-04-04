### Instructions for Release Android

1. **Increment Version Code and Change Version Name in build.gradle**
   
   - Open `build.gradle`    .
   - Increment the version code by 1.
   - Change the version name.

![Screenshot 2024-03-21 110758](https://github.com/BBCWiki/IPos/assets/164161230/88b4b84b-b670-49a7-8ccf-3f9e888afa9d)



2. **Generate Sig ned Bundle**
   
   - Click on triple dots (...)  → build  → Generate signed bundle.
   - Proceed by clicking "Next" on all prompts in the pop-up window.


![Screenshot 2024-03-21 111420](https://github.com/BBCWiki/IPos/assets/164161230/51a2d81a-a381-4831-9c13-c9b5879ec0ef)


3. **Deployment Process**
  
   - Navigate to the release folder.
   - Copy everything inside.
   - Paste the copied contents to \\10.5.6.114\wwwroot\IPOS\Android.
   - Rename the files if necessary to match the updated version.
   - Move the old version to the "Older Versions" directory.

