# The Third Sprint Planning


## Sprint goal

Here are the US we will implement this sprint.

* #US1 - 作为一个3-5岁的宝宝，在在学动物之学一学界面，学完了一种动物可以点击屏幕任何一处，界面会显示下一个要学习的动物.
* #US2 - 作为一个3-5岁的宝宝，在学动物之认一认界面，可以通过点击16种动物的图片来测试自己是否正确地将动物名及动物模样对应了，以便父母了解宝宝学习动物的状况.
* #US3 - 作为一个3-5岁的宝宝，在学数字之开始学习界面，数完了几只动物，知道了数字是怎么写，就可以点击界面任意一处，进入下一个数动物学数字画面.
* #US4 - 作为一个3-5岁的宝宝，在学字母之START界面，通过找出8张图片里与下面字母一致的字母图片，点击那张图，可以进入下一关，以便父母了解宝宝认识英文字母的状况.
* #US5 - 作为一个未注册的用户，可以在摇篮曲界面的左边抽屉式布局界面点击上方头像灰暗的图片，进入注册页面。可以在注册页面键入手机号、昵称、密码并确认密码，以完成新用户注册.
* #US6 - 作为一个已注册的用户，可以在摇篮曲界面的左边抽屉式布局界面点击上方灰暗的头像图片，进入登录页面。可以在登录页面键入手机号和密码，进行登录.
* #US7 - 作为一个用户，在录音界面，录音完成后可以进行保存，以便下次播放给宝宝听.
* #US8 - 作为一个已注册并且已登录的用户，在摇篮曲之发现摇篮曲界面，可以将感兴趣的摇篮曲添加到播放列表界面里的播放列表中.
* #US9 - 作为一个未登录的用户，不管是否注册，都不可以在发现摇篮曲之发现摇篮曲界面将感兴趣的添加到播放列表的列表中.
* #US10 - 作为一个用户，在摇篮曲之发现摇篮曲界面，可以选择摇篮曲列表中的任意一首歌曲，点击其歌名，进入播放页面，开始播放选中的歌曲，可以对歌曲的播放进行暂停和开始操作.
* #US11 - 作为一个用户，在歌曲播放界面，如果想听别的歌曲，可以在手机按回退按钮回到前一步的列表，进行其他歌曲的选择并播放.
* #US12 - 作为一个用户，在摇篮曲之妈妈的摇篮曲界面，可以对已录制的摇篮曲列表中的歌曲进行删除操作.
* #US13 - 作为一个用户，在摇篮曲之妈妈的摇篮曲界面，可以选择摇篮曲列表中的任意一首录音音频，点击其文件名，进入播放页面，开始播放选中的摇篮曲，可以对歌曲的播放进行暂停和开始操作.
* #US14 - 作为一个用户，在摇篮曲之播放列表界面，可以选择摇篮曲列表中的任意一首录音音频，点击其文件名，进入播放页面，开始播放选中的摇篮曲，可以对歌曲的播放进行暂停和开始操作.
* #US15 - 作为一个用户，在摇篮曲之播放列表界面，可以对列表中的歌曲进行删除.

## Label

**Sprint 3 backlog**

## Decompose each story into tasks

* #US1
    * #T1 - 实现界面上的动物名和动物图片同步变换，点击界面任意一处可以进入下一画面。
* #US2
    * #T2 - 实现16张动物图片中与界面显示的待辨认动物名对应的动物图片被选中能进入下一关，选中其他图片则停留在本关。
* #US3
    * #T3 - 实现界面上的动物数量和对应数字图片同步变换，点击界面任意一处可以进入下一画面。
* #US4
    * #T4 - 实现8张字母图片中与界面显示的待辨认字母对应的字母图片被选中能进入下一关，选中其他图片则停留在本关。
* #US5
    * #T5 - 设计用户登录和未登录的头像。
    * #T6 - 实现点击头像任意一处可以切换到注册/登录页面。
    * #T7 - 实现注册/登录页面可以自由滑动切换。
    * #T8 - 设计注册界面布局。
    * #T9 - 实现文本数据输入后点击注册可以进行输入的格式检查。
    * #T10 - 实现点击注册按钮可以把新注册用户输入的无误的信息保存到数据库。
* #US6
    * #T11 - 设计登录界面布局。
    * #T12 - 实现登录信息输入后点击登录按钮可以进行输入的格式检查。
    * #T13 - 实现登录信息输入后点击登录按钮可以与数据库中保存的数据进行比较。
    * #T14 - 实现登录信息输入正确后，登录状态为已登录，用户头像点亮。
    * #T15 - 实现登录信息输入错误后，系统发出提醒，不能登入。  
* #US7
    * #T18 - 
    * #T19 - 
    * #T20 - 
    * #T21 - 
    * #T22 - 



## Assign the tasks to dev

* #T1
    * Developer: 陈毓
    * Time: 1.5 Hours (Implementation)
* #T2
    * Developer: 陈毓
    * Time: 4 Hours (Implementation)
* #T3
    * Developer: 吴学凤
    * Time: 1.5 Hours (Implementation)
* #T4
    * Developer: 张晓霞
    * Time: 6 Hours (Implementation)
* #T5
    * Developer: 吴学凤
    * Time: 2 Hours (Research + Design)
* #T6
    * Developer: 张晓霞
    * Time: 0.5 Hours (Implementation)
* #T7
    * Developer: 张晓霞
    * Time: 3 Hours (Research + Implementation)
* #T8
    * Developer: 吴学凤
    * Time: 3 Hours (Design + Implementation)
* #T9
    * Developer: 张晓霞
    * Time: 2 Hours (Implementation)
* #T10
    * Developer: 陈毓
    * Time: 5 Hours (Implementation)
* #T11
    * Developer: 葛彦宏
    * Time: 3 Hours (Design + Implementation)
* #T12
    * Developer: 张晓霞
    * Time: 2 Hours (Implementation)
* #T13
    * Developer: 张晓霞
    * Time: 4 Hours (Research + Implementation)
* #T14
    * Developer: 陈毓
    * Time: 2 Hours (Research + Design)
* #T15
    * Developer: 吴学凤
    * Time: 1 Hours (Implementation)
* #T16
    * Developer: ？
    * Time: 1 Hours (Implementation)
* #T17
    * Developer: 
    * Time: 1 Hours (Implementation)
* #T18
    * Developer: 
    * Time: 1 Hours (Implementation)
* #T19
    * Developer: 
    * Time: 1 Hours (Implementation)
* #T20
    * Developer: 
    * Time: 1 Hours (Implementation)