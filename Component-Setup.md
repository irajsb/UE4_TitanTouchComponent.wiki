# All sizes need to be designed for a 1280*720 Screen if res changes code Re-Aranges Components automatically 
## To Make A fixed joystick you need to set type to Joy Stick Assign all 4 images(can be same image) assign visual Size and set square size=0,0 and set thumb clamp >0  and functional radius>0
![](https://github.com/irajsb/UE4_TitanTouchComponent/blob/master/.github/JoyA.png)
***
### To Make A joystick Having a activate area you need to set type to JoyStick Assign all 4 images(can be same image) assign visual Size and set square size=X,Y and set thumb clamp >0 and functional radius>0
![](https://github.com/irajsb/UE4_TitanTouchComponent/blob/master/.github/JoyD.png)

***
## To Make A Dynamic joystick  you need to set type to JoyStick Assign all 4 images(can be same image) assign visual Size and set square size=X,Y and set thumb clamp >0 .Then register component to tick and(Tick rate need to be >0 and register tick checked) set follow touch size >0. and functional radius>0.
![](https://github.com/irajsb/UE4_TitanTouchComponent/blob/master/.github/JoyE.png)

***

***
![](https://github.com/irajsb/UE4_TitanTouchComponent/blob/master/.github/JoyG.png)
## To Make a button you need to set type to button assign 2 images and set visual size and  functional radius>0
![](https://github.com/irajsb/UE4_TitanTouchComponent/blob/master/.github/JoyF.png)

***


***
## To make a swipe/panning area you need to set square size >0 p.s pan area can be full screen by setting size to a big number
![](https://github.com/irajsb/UE4_TitanTouchComponent/blob/master/.github/JoyG.png)