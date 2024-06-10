# Instructions for Alex to update AHK Scripts

To update my scripts within vscode;
- Close all open scripts
- On the right side of the window click the source control icon  
![image](https://github.com/Tomshiii/ahk/assets/53557479/cf594a4a-56dc-4bd0-92a9-75b1621cd248)
- Under `Source Control` click the three dot menu to the right of `ahk`  
![image](https://github.com/Tomshiii/ahk/assets/53557479/72c656d7-454c-41ed-a0e2-b962de584ccd)
- Click `Stash`   
![image](https://github.com/Tomshiii/ahk/assets/53557479/16ac5917-c011-47b5-9a8f-faacace79ae2)
    - On the top of the window, this should appear;  
    ![image](https://github.com/Tomshiii/ahk/assets/53557479/d65b1199-83c3-46c4-b84a-3144ddc9fe49)  
    - Ignore it, and simply hit <kbd>Enter</kbd>
- Once again hit the three dot menu to the right of `ahk`  
![image](https://github.com/Tomshiii/ahk/assets/53557479/72c656d7-454c-41ed-a0e2-b962de584ccd)
- Click `Pull`  
![image](https://github.com/Tomshiii/RandomFiles/assets/53557479/b353c116-f866-45e8-8304-9bd7e8e29db3)
- Click `Pop Latest Stash`  
![image](https://github.com/Tomshiii/ahk/assets/53557479/1e2397ba-d197-41c0-8756-0f173801ae5e)
- If it states there are merge conflicts, but the only conflict is the prem UIA ini file, simply copy over the left side to the right side then when premiere is open right click on the taskbar icon for my script and click `Set Prem_UIA Values`
- Go back to the `Explorer` window  
![image](https://github.com/Tomshiii/ahk/assets/53557479/8d2d1af8-d7a3-45aa-a846-5e2521cb1fbe)
- Navigate to `Support Files > Release Assets > Adobe SymVers > generateAdobeSym.ahk`, click it so it opens, then press <kbd>F5</kbd>  
![image](https://github.com/Tomshiii/ahk/assets/53557479/898cb598-6574-49e3-8088-a535accbe585)
- Reopen scripts by going into `..\PC Startup\` then running `PC Startup_alex.ahk`