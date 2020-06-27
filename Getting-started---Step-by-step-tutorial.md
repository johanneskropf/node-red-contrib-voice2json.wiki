When getting started with these nodes, the information on the readme page might be overwhelming.  Therefore we advise to start with this tutorial, and read the related section on the readme page when more detailed information is required.

1. ***Install this node*** via following command in your Node-RED directory:
   ```
   npm install johanneskropf/node-red-contrib-voice2json
   ```

1. ***Install voice2json*** as a (precompiled) Debian package or Docker container (see this readme [section](https://github.com/johanneskropf/node-red-contrib-voice2json#voice2json-installation)).

1. ***Download the profile*** of your preferred [language](http://voice2json.org/#supported-languages) (see this [section](https://github.com/johanneskropf/node-red-contrib-voice2json#language-profile-installation) ) into a sub-directory of your *home* folder.

1. ***Create a config node***, where you enter the profile directory from the previous step:

   ![profile_directory](https://user-images.githubusercontent.com/14224149/85930744-2d824d80-b8bf-11ea-83d8-40b16536e749.png)

1. ***Load the content of the sentences.ini file*** (which ships with the downloaded profile) *once* into the config node, via the "load sentences" button: 

   ![Load sentences](https://user-images.githubusercontent.com/14224149/85930720-f6ac3780-b8be-11ea-8b23-9c4e61bda543.png)

1. ***Add custom sentences*** that need to be recognized, using this [syntax](http://voice2json.org/sentences.html).

1. Optionally ***add slots*** via the second tabsheet of the config node (see this [section](https://github.com/johanneskropf/node-red-contrib-voice2json#config-node)).

1. ***Import the demo flow*** via the Node-RED *"Import"* menu:

   ![Import menu](https://user-images.githubusercontent.com/14224149/85931137-696ae200-b8c2-11ea-8d79-60daeb90ddd6.png)

1. ***Start the training*** by injecting the *"train"* command into the Training-node.  After a while this node will be trained to recognize the specified sentences.
