Welcome to the android_device_meizu_bicot wiki!

first, have a nice day, hope you felling happy when read this page. hahaha


after about 2 month i try to building rom, some error show for me and i need to fix it. almost it come from build core lineage, hmm

Just goto folder patch_for_lineage_folder in this repo. replace all folder in that to lineage stock folder.

About property_get and set_cpuset_policy error(issues #23), idont know how can use this func right way so i remove/change that. if you see that error when build, goto code make error, bypass it.^^

- Update 02/01/2019: first compiled system.img done, but when i flash to phone, have something not right:(. system pack like pri-app, app, framework, data, ... will place in /system but it not :(. it was place in /system/system ... lol are u kidding me???? . sad. so when press reboot in twrp, it show no OS installed. you know what happend. my first build fail/. i think it come from BOARD_BUILD_SYSTEM_ROOT_IMAGE := true config. im in trying. ^^

