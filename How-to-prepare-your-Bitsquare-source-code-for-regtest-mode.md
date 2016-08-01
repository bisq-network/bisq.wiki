The classic Bitsquare installation doesn't accept the arbitration key for regtesting. You have to modify some lines of the Bitsquare source code to make the key work.

# Download the needed sources and prepare Bitsquare
You have to download the BitcoinJ fork and Bitsquare as shown [here](https://github.com/bitsquare/bitsquare/blob/master/doc/build.md). Just follow the steps 1 to 7.

# Edit the source code
To enable the dev key for the Arbitration you have to edit the file bitsquare/core/src/main/java/io/bitsquare/arbitration/ArbitratorManager.java. Use the text editor you like.  Navigate to the line 87 and put a comma at the end of the line. Press return to go to the next line and paste the following line:
`"027a381b5333a56e1cc3d90d3a7d07f26509adf7029ed06fc997c656621f8da1ee"`

It should look like this:

`private static final List<String> publicKeys = new ArrayList<>(Arrays.asList(
            "03697a499d24f497b3c46bf716318231e46c4e6a685a4e122d8e2a2b229fa1f4b8",
            "0365c6af94681dbee69de1851f98d4684063bf5c2d64b1c73ed5d90434f375a054",
            "031c502a60f9dbdb5ae5e438a79819e4e1f417211dd537ac12c9bc23246534c4bd",
            "02c1e5a242387b6d5319ce27246cea6edaaf51c3550591b528d2578a4753c56c2c",
            "025c319faf7067d9299590dd6c97fe7e56cd4dac61205ccee1cd1fc390142390a2",
            "038f6e24c2bfe5d51d0a290f20a9a657c270b94ef2b9c12cd15ca3725fa798fc55",
            "0255256ff7fb615278c4544a9bbd3f5298b903b8a011cd7889be19b6b1c45cbefe",
            "024a3a37289f08c910fbd925ebc72b946f33feaeff451a4738ee82037b4cda2e95",
            "02a88b75e9f0f8afba1467ab26799dcc38fd7a6468fb2795444b425eb43e2c10bd",
            "02349a51512c1c04c67118386f4d27d768c5195a83247c150a4b722d161722ba81",
            "03f718a2e0dc672c7cdec0113e72c3322efc70412bb95870750d25c32cd98de17d",
            "028ff47ee2c56e66313928975c58fa4f1b19a0f81f3a96c4e9c9c3c6768075509e",
            "02b517c0cbc3a49548f448ddf004ed695c5a1c52ec110be1bfd65fa0ca0761c94b",
            "03df837a3a0f3d858e82f3356b71d1285327f101f7c10b404abed2abc1c94e7169",
            "0203a90fb2ab698e524a5286f317a183a84327b8f8c3f7fa4a98fec9e1cefd6b72",
            "023c99cc073b851c892d8c43329ca3beb5d2213ee87111af49884e3ce66cbd5ba5",
            "0274f772a98d23e7a0251ab30d7121897b5aebd11a2f1e45ab654aa57503173245",
            "027a381b5333a56e1cc3d90d3a7d07f26509adf7029ed06fc997c656621f8da1ee"
));`

Now you are ready to compile Bitsquare.

# Compile Bitsquare
To compile Bitsquare you just need to follow step 8 from [here](https://github.com/bitsquare/bitsquare/blob/master/doc/build.md)

Now you are ready to use the testing key for Arbitration in regtest mode!

**It's not recommended to use this modified version of Bitsquare for normal mode! Just create two installations of Bitsquare (one for regtest, one for normal mode).**