Registration of an arbitrator is protected by a key pair. For development environment you can use the pre-defined developer key which gets enabled by a development flag in the source code.

You have to edit the file bitsquare/core/src/main/java/io/bisq/common/app/DevEnv.java. 
Set USE_DEV_PRIVILEGE_KEYS and DEV_MODE to true.

This enables a developer key which can be used as well for all other privileged activities which are protected by a key pair (registering arbitrator, sending a private message, sending an alert or update info,...).

For registration of the arbitrator you need to navigate to the Account screen and click alt+r. This opens the  registration page and you get pre-filled the developer private key to enter that screen. There you can register the arbitrator.

Take care to not use the version with the modified DevEnv flags in production mode!