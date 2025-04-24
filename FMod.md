# FMod
  
## What is FMOD?
Fmod is an audio management software, plugin and framework used for adaptive audio in games. With the use of parameters, FMod can change audio on the fly, or just play audio, acting as a replacement for Unity's built in audio system. For this project, we're using [FMod Studio](https://www.fmod.com/download#) and the [FMod for Unity package](https://www.fmod.com/download#). 
  
## FMod Studio basics
  
### FMod Studio
Fmod Studio is a DAW in which you define parameters and make events. It is separate from Unity, though the project's FMod user can link Unity with FMod for easier testing (This is discouraged as it can cause merge conflicts). 
Since FMod studio is it's own program in of itself, I recommend you follow the official tutorial video series if you wish to use it. It can be found [here](https://youtube.com/playlist?list=PLp4vT3ssm5SUgEJpDeA0Nb-1BKGxnDu2m&si=5ejjJjDjpDIbOcGL)
> [!WARNING]  
> In Unity, the FMod package has an option to change it's build path. By default, it will choose "FMod Studio". This will cause issues with revision control, so change it to "Multiple Builds", and change the directory to the FMod builds in your Unity asset directory.
  
### FMod terms
* **Events**: Are used in the engine to play audio. 
* **Oneshot**: A oneshot is an instance of audio that plays an event off once, or till loop, and then destroys itself. Basically a temporary instance. 
* **Instance**: An instance of FMod audio. It will play until either the audio is complete, or when it is told to stop in a script. 
* **Parameter**: A variable used to change FMod audio in some way. Can be changed in code. 
* **Busses**: Audio Busses group events together to change that group's audio.
  
### Fmod Cheat Sheet
  
#### Playing a Oneshot
To play a single instance of an FMod event, you need to call a "Oneshot". This does not need further referencing so it can be thrown really anywhere. 
>```C#
>private void PlayAudio()
>{
>    FMODUnity.RuntimeManager.PlayOneShot("event:/EventLocation");
>}
>```
Inside of the PlayOneShot, the parameter is a string of the directory path for the event. This can easily be gotten by:
* right clicking the event in Studio and clicking "Copy Path":

![image](https://github.com/user-attachments/assets/659a0716-6758-4228-87d6-b1f4682a64b7)

* Going to the event browser in Unity and clicking on "Get Full Path:

![image](https://github.com/user-attachments/assets/bbc12563-840b-4528-b20c-0f75234525f7)
  
#### Loading The Samples:
Calling Oneshots for the first time instantiates FMod. This can cause a lag spike depending on the machine, and especially in the Unity Editor. 
To remedy this, you can add this line of code to your Audio Handler's start method:
>```C#
>private void Start()
>{
>    FMODUnity.RuntimeManager.WaitForAllSampleLoading();    
>}
>```
  
#### Defining an FMod instance
Instances are a bit more permanent. It's easier to edit any parameters on them and they're less likely to be lost than a OneShot. First you must define an Instance as a variable. 
>```C#
>private FMOD.Studio.EventInstance _exampleInstance;
>```

Then do this in a function to assign an event to it.
>```C#
>_exampleInstance = FMODUnity.RuntimeManager.CreateInstance("event:/ExampleEvent");
>```

Then do this to play the instance.
>```C#
>_exampleInstance.start();
>

Stopping an instance can be tricky. You need to actually define how to stop the instance. For now, let's have it be immediate. Other methods can be found online. 
>```C#
>_exampleInstance.stop(FMOD.Studio.STOP_MODE.IMMEDIATE);
>```
  
#### Editing a parameter
Editing a parameter is highly encouraged to only do to an FMod instance. Here's the line to edit an Instance's parameter
>```C#
>_exampleInstance.setParameterByName("ParameterName", parameter_value);
>```
Here, the "ParameterName" should be replaced with the Parameter name you want to edit. parameter_value is the given value. So if you need to set a parameter called "Angry" from 0 - 1 to change the music's state, you'd put in:
>```C#
>_exampleInstance.setParameterByName("Angry", 1);
>```
  
#### FMOD Bus Control
To change set up FMOD Audio busses, you first make a global variable of an FMOD bus, then set it to the file path of the FMOD bus in FMOD Studio.
>```C#
>private FMOD.Studio.Bus _masterBus;
>
>private void Start()
>{
>    _masterBus = FMODUnity.RuntimeManager.GetBus("bus:/Master");
>} 
>```
  
The file path can be gotten by copying said path in studio. Simply go to Window -> Mixer. You can find the busses and the bus groups there, then right click the bus in the group hierarchy:  
  
![image](https://github.com/user-attachments/assets/5e0989ea-1f50-43e8-8513-a372e81bf316)
  
  
To actually change the audio, there's a function that changes the volume level. You can have anything effect it, here I have a function that sets the volume to the function parameter:  
  
>```C#
>
>private void SetMasterVolume(float volume)
>{
>    MasterVolume = volume; //MasterVolume is a global float variable that's meant to be the default volume level
>
>    _masterBus.setVolume(MasterBus)
>}
>```