## Starting the Controller
To run the controller:
```bash
bazel run //src/main/java/edu/bu/vip/multikinect/controller:main
```

To access the web console, go to [http://localhost:8080](http://localhost:8080) in your web browser.

You can also access the web console from other machines if you are on the same network, have the 
proper firewall rules, etc. configured.

## Connecting the Cameras
Once you've started the Camera program. Enter the IP of the controller.

Then hit "Connect."


## Using the Controller
Before you can begin recording data, you first need to calibrate the system. To create a calibration, click the "New Session" button:

Then click "Add Calibration":
![add calibration](usagescreenshots/add_calibration.png)

Enter a name for the calibration and click "Create":
![new calibration](usagescreenshots/new_calibration.png)

The controller needs data to calculate the calibration. To record data, click the "New Recording" button.
> NOTE: For calibration to work properly, only 1 person can be in view of the cameras at once
![calibration record data](usagescreenshots/calibration_new_recording.png)

Once you start recording, make sure you are in view of both cameras. When you're finished, click "Stop Recording":
![calibration record stop](usagescreenshots/calibration_stop_recording.png)

Wait for the data to be processed. When processing is complete, an error graph should appear:
![calibration error](usagescreenshots/calibration_error.png)

To finish creating the calibration, click "Finish":
![create session](usagescreenshots/create_session.png)

Now to finish creating your session, input a name and select the correct calibration from the list. Multiple sessions can share the same calibration:
![select session](usagescreenshots/select_session.png)

The new session should appear in the table. Select it:

You should now see a view of what the cameras are detecting. To start recording data, click "New Recording":
![session home](usagescreenshots/session_home.png)

Give the recording a name. Once you hit "Create", the system will begin recording.
![new recording](usagescreenshots/new_recording.png)

You can view the length of the recording in the table below the camera preview. To stop recording, hit "Stop Recording":
![recording data](usagescreenshots/recording.png)

Your new recording should appear in the recordings list:
![finished recording](usagescreenshots/finished_recording.png)