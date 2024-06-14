## Instructions for Release iOS

1. Click on **iPOS**.
2. Under TARGETS, click on iPOS → Under Identity, scroll down and look for Version.
     - Modify it like 4.YY.MMVV where:
     - YY is the Year
     - MM is the Month
     - VV is the Version for that month
     - Example: 4.24.0301 (first version from March 2024)
     - Build : Modify it to be like the Version but without the "."


![Screenshot 2024-03-25 175625](https://github.com/BBCWiki/IPos/assets/164161230/12fc12a9-b903-4da4-8e39-ae02dc4b3716)


### Product

- After that `Click` on Product → Archive.

### Release Process

**Via App Store**
1. After it’s finished, a new window will appear. 
2. Select the latest version and click on `Distribute App`.
3. Choose Custom and click `Next`.
4. Select App Store Connect, then `Upload`.
5. Click `Next` until `Upload` appears, then click on `Upload`.

**Via Client Server**
1. `Right` click on the specific version.
2. Click on `Show` in Finder.
3. Archive the file and put it on the client’s server.

**In - House**
  
1.Navigate to the release folder.
2.Copy everything inside.
3.Paste the copied contents to \\10.5.6.114\wwwroot\IPOS\iOS\{Client Name}.
4.Rename the files if necessary to match the updated version.
5.Move the old version to the "Older Versions" directory.