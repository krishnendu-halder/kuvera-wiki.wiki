# Installation guide of Android SDK 

A step by step guide is provided below to download an android studio, install it, and set up the android emulator with SDK manager.  

### Download and Install
 * Navigate [here](https://developer.android.com/studio)
 * Then click on download button
 * Once downloaded, install it as a normal application

### System variable PATH setup
For a safe side, a system variable can be set in the machine before creating any emulator. To do that please follow the below steps.

  * Navigate to `This PC` 
  * Perform `Right Click` and select `Properties`
  * Click on `Advanced system settings` 
  * Click on `Environment Variables` button
  * Under `System variables` section, click on `New` and add `ANDROID_HOME` variable

    ![android_home](https://user-images.githubusercontent.com/68421244/91011862-bb01c580-e602-11ea-88cf-1e58b85a3ed6.PNG)
  
  * Click on `Path` and then `Edit` 
  * And then add two new environment variables by clicking on the `New` button, as shown in the snapshot below.

    ![edit_path_android_home](https://user-images.githubusercontent.com/68421244/91012085-1d5ac600-e603-11ea-88bf-9e6ac1bc3820.PNG)
   * Click on `Ok`

### Download Android SDK
Once the installation is completed, follow the below steps to set up an emulator using the SDK manager.

 * Launch `Android Studio` 
 * Click on `Tools` from the top menu bar
 * Select `SDK Manager` 
 * Under `Android SDK` section choose the respective android platforms from `SDK Platforms` tab on which the test will run
    ![android_platform](https://user-images.githubusercontent.com/68421244/91016520-7ed26300-e60a-11ea-9140-f4a62870767e.PNG)

 * Now check the checkbox called `Show Package Details` and check only required component details of the platform
    ![components](https://user-images.githubusercontent.com/68421244/91016908-23ed3b80-e60b-11ea-928d-764be014faa0.PNG)

 * Click on `Ok` button and accept the terms, it will start downloading the components 

### Setup Android Emulator

 * Under Android Studio click on `Tools` from the top menu bar
 * Select `AVD Manager` (One dialogue will appear)
 * Click on `Create Virtual Device` button
  