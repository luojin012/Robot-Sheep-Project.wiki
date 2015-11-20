###Let's make a movable telepresence robot：
![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/Rsheep_3.jpg)
[video link0](http://v.youku.com/v_show/id_XMTM4ODE0NzA3Ng==.html?from=s1.8-1-1.2)  [video link1](http://v.youku.com/v_show/id_XMTM5MDc3NDE0OA==.html?from=y1.7-1.2)![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/Rsheep_4.jpg)
***
  This robot use smart phone as the brain, so you can do audio/video/data 
Communicatie remotely with wifi anywhere.     
you can also change its code or add your html5 code into it.
![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/communicate.jpg)
***
**1.Material list:**

  we can buy all the following material from alibaba or taobao ebay ...

|          |             |  |
| ------------- |:-------------:| -----:|
| car chassis,motors,driver | $27.00  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/carboard.jpg)  |
|PT Pan/Tilt Camera Platform| $0.50   |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/fpv.jpg)  |
|two 9g Servo| $2.20  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/duoji.jpg)  |
| phone clamp | $1.60  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/jiazhi.jpg)  |
| Li batteray 7.4V 2200mAH| $4.30  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/batteray.jpg)  |
|7.4V charging line| $1.00  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/usbchange.jpg)  |
|ABS plastic sheet|  $0.80 |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/abs.jpg)  |
| screws  | $0.20  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/ding.jpg)  |
| MCU control board| $8.00  |![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/hardboard.jpg)  |
total:$46.3  

**2.MCU control board:**     
   Following is the schematic circuit diagram of MCU control board.    
* MCU chip:STC12C5AXXX;   
* USB to UART chip: FTD311D;    
* Source code :[Rsheep app](https://github.com/luojin012/Robot-Sheep-Project)       
* And you can also use Arduino board instead.

![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/car_sch.jpg)

![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/Rsheep_car0.jpg)

**3.install the Rsheep.apk, or change the UI html5 code and then repack it.**

![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/software.jpg)

  If you want to design you own app,the Apktool is needed for you to uncompress and repack the Rsheep.apk.
get the Apktool from:  [http://code.google.com/p/android-apktool/](http://code.google.com/p/android-apktool/)

|          |             |  |
| ------------- |:-------------:| -----:|
|Uncompress|	 apktool d file.apk||
|Modify Files| Modify desired values, drawables etc||
|Repackage to Apk| apktool b foldername new_akp.apk||
|Sign the Repackaged Apk|jarsigner -verbose -keystore my-release-key.keystore ./HelloWorld/dist/HelloWorld.apk alias_name OR java -jar signapk.jar certificate.pem key.pk8 app.apk  app-signed.apk||

Modified Apk needs to be signed.
In order to sign the modified Apk, use jarsigner or Signapk

**Jarsigner **(Asuming you have the keystore)
Use Jarsigner with java 1.6 and not 1.7
Issues with jar signer check below
Check the Jarsigner differences in java 1.6 and 1.7

**SignApk**
Generating keys for Signapk
http://android-dls.com/wiki/index.php?title=Generating_Keys

For Clear implementation, refer   
http://akashkhaitan.soulastral.com/android/unpackingandrepackingapk   
http://blog.apkudo.com/2012/10/16/reverse-engineering-android-disassembling-hello-world/    
http://forum.xda-developers.com/showthread.php?t=1466100     
http://madteam.co/news/2011/10/how-to-use-apktool/    




telepresence:
 with this RSheep robot,I can play with my daughter remotely in my company
everyday noon.the Rsheep app and robot source code is here
[Rsheep app](https://github.com/luojin012/Robot-Sheep-Project)

![](https://github.com/luojin012/Robot-Sheep-Project/blob/master/doc/remote50.jpg)

I hope this can help you, if you have any questions please contact me niujl123@sina.com. enjoy yourself!`(*∩_∩*)′