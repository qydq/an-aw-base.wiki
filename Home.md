Welcome to the an-aw-base wiki!
what's can i do in there ?
ok  ,if you meet the problem "getMergedManifest failed Manifest merger failed with multiple errors, see logs "

in android studio log "Error:Execution failed for task ':app:processDebugManifest'.
> Manifest merger failed with multiple errors, see logs"

how can i solve the problem 

i find in stackoverflow someone say ,

Open application manifest(AndroidManifest.xml) ,click on Merged Manifest.Check image

you can find this 
"Merging Errors: Error: tools:replace specified at line:7 for attribute android:name, but no new value specified app main manifest (this file), line 6 Error: Validation failed, exiting app main manifest (this file)"

there is my androidmanifest.xml code 

 <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        tools:replace="android:name"
        android:theme="@style/AnAppTheme">

so i remove the tag "android:replace="android:name"

and last , clean the project , sync the project with gradle files

the problem is solved 

if you don't solute this problem ,you can remove multiple Activity ,
or please send me a mail from qyddai@gmail.com 

