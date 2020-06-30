When getting started with these nodes, the information on the readme page might be overwhelming.  Therefore we advise to start with this tutorial, and read the related section on the readme page when more detailed information is required.

1. ***Install this node*** via following command in your Node-RED directory:
   ```
   npm install johanneskropf/node-red-contrib-voice2json
   ```

1. ***Install voice2json*** as a (precompiled) Debian package or Docker container (see this readme [section](https://github.com/johanneskropf/node-red-contrib-voice2json#voice2json-installation)).

   Remark: the Debian package will run faster compared to the Docker container.

1. ***Download the profile*** of your preferred [language](http://voice2json.org/#supported-languages) (see this [section](https://github.com/johanneskropf/node-red-contrib-voice2json#language-profile-installation) ) into a sub-directory of your *home* folder.

1. ***Create a config node***, where you enter the profile directory from the previous step:

   ![profile_directory](https://user-images.githubusercontent.com/14224149/85930744-2d824d80-b8bf-11ea-83d8-40b16536e749.png)

   Remark: when you have installed multiple language profiles, you will need to create a separate config node for each of those profiles.

1. ***Load the content of the sentences.ini file*** once into the config node, via the "load sentences" button: 

   ![Load sentences](https://user-images.githubusercontent.com/14224149/85930720-f6ac3780-b8be-11ea-8b23-9c4e61bda543.png)

   Remark: when you download a language profile, the profile will contain such a sentences.ini file (with some example sentences).

1. ***Add your own sentences*** that need to be recognized, using this [syntax](http://voice2json.org/sentences.html).

1. Optionally ***add slots*** via the second tabsheet of the config node (see this [section](https://github.com/johanneskropf/node-red-contrib-voice2json#config-node)).

   Remark: most probably you won't need this in the beginning, but it is a very powerful extension of your system.

1. ***Import the demo flow*** via the Node-RED *"Import"* menu:

   ![Import flow](https://user-images.githubusercontent.com/14224149/86164460-18e9c380-bb12-11ea-8c34-42871ec92414.png)

1. ***Drop the demo flow*** in your flow editor:

   ![Demo flow](https://user-images.githubusercontent.com/14224149/86164647-636b4000-bb12-11ea-8862-76ecea450892.png)

   Remark: this flow allows you to analyze speeches from (pre-installed) wav files, so there is no need to install a real microphone.

1. ***Train your system*** by clicking the button of the *"Start Training"* Inject node, which injects the *"train"* command into the Training-node.

   Remark: after the training (which takes some time), the system should be able to recognize your sentences in the config node.  Don't remember to train the system again, every time the sentences have been changed!

1. ***Start the STT (speech-to-text) recognition*** by clicking the button of one of both *"Execute STT"* Inject nodes, to inject the [garage.wav](https://github.com/johanneskropf/node-red-contrib-voice2json/raw/master/wav/garage.wav) or the [time.wav](https://github.com/johanneskropf/node-red-contrib-voice2json/raw/master/wav/time.wav) file.  The STT node will analyze the WAV file and send an output message containing the recognized ***text**.

   Remark: the STT node needs to be started in advanced.  That can be accomplished by clicking the button of the *"Start"* Inject node, or let the STT node automatically start when the first message arrives (but then it will take longer to analyze that first message).  Note that the output of the Training node is wired to the STT node, because the STT node needs to be restarted after each training!

1. ***The TTI (text-to-intent) recognition*** will analyze the plain text output (of the STT node), and try to find the required information in that plain text.

   For example, suppose you have specified the following sentence:
   ```
   [ChangeLightState]
   turn [the] ( | garage light) {name} (on | off) {state}
   ```

   This in fact means:
   + The word *"the"* is optional.
   + The name of the light will be *"living room lamp"* or *"garage light"*.
   + The state of the light will be *"on"* or *"off"*.

   And the STT node outputs the following plain text:
   ```
   turn the garage light off
    ```
   Then the TTI node will see that the name of the light is in this case *"garage light"*, and the state of the light is *"off"*.
   As a result, the TTI node will send an output message with ```msg.name="garage light"``` and ```msg.state="off"```

1. ***Control your Node-RED flow*** based on these output message fields ...

Congratulations!!  You have setup your own local voice recognition system.
By playing with sentences (and slots) you can now start building a more advanced system.
As soon as you are confidence with this, plugin a microphone to start recognizing your own voice (instead of the pre-installed waf files)...