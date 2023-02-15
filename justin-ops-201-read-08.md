https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/

https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/

What is the Windows Registry, and How Does It Work?

-The Windows registry is a collection of several databases. There are system-wide registry settings that apply to all users, and each Windows user account also has its own user-specific settings.

-On Windows 10 and Windows 7, the system-wide registry settings are stored in files under C:\Windows\System32\Config\ , while each Windows user account has its own NTUSER.dat file containing its user-specific keys in its C:\Windows\Users\Name directory. You can’t edit these files directly.

Why You Might Want to Edit the Registry

-The registry itself is a big mess of a database, and you won’t find much by clicking through it yourself, of course. But you can often find “registry hacks” online that tell you what settings you need to change to accomplish a particular task.

-This is especially useful when you’re looking for options that aren’t normally exposed in Windows. Some things you can only achieve by hacking the registry. Other settings are available in [Group Policy](https://www.howtogeek.com/125171/htg-explains-what-group-policy-is-and-how-you-can-use-it/) on [Professional editions of Windows](https://www.howtogeek.com/222458/should-you-upgrade-to-the-professional-edition-of-windows-10/), but you can usually change them in a Home edition of Windows by tweaking the registry.

How to Edit the Registry

-[Editing the registry](https://www.howtogeek.com/school/using-windows-admin-tools-like-a-pro/lesson5/) is pretty simple. All of our registry-editing articles show off the entire process, and it’s easy to follow. But here’s a basic look at the process.

-To get started, you’ll open the Registry Editor application. To do so, press Windows+R to open the Run dialog. Type “regedit” and then press Enter. You can also open the Start menu, type “regedit.exe” into the search box, and press then Enter.

-You’ll be asked to agree to a User Account Control prompt before continuing. This gives the Registry Editor the ability to modify system settings.

# Some Cool Registry Hacks For You to Try #

-[Display a Message at Sign In](https://www.howtogeek.com/15771/display-a-text-message-during-bootup-of-windows-7/): You can make Windows always show a message whenever someone signs into your PC.
-
[Enable Windows Defender’s Secret Crapware Blocker](https://www.howtogeek.com/360648/how-to-enable-windows-defender%E2%80%99s-secret-crapware-blocker/): On Windows 10, Windows Defender automatically scans for malware in the background. It can protect you from “potentially unwanted programs” (PUPs) too if you change a registry setting.
-
[Clean Up Your Messy Context Menu](https://www.howtogeek.com/1348/how-to-clean-up-your-messy-windows-context-menu/): You can manually remove entries from the cluttered context menu on your desktop or in the file manager via the registry.
-
[Add Any Application to Your Desktop’s Context Menu](https://www.howtogeek.com/107965/how-to-add-any-application-shortcut-to-windows-explorers-context-menu/): You can add any application to your desktop’s context menu. Right-click your desktop and select the entry to launch it quickly.
-
[Add “Open With Notepad” to the Context Menu for All Files](https://www.howtogeek.com/1000/add-open-with-notepad-to-the-context-menu-for-all-files/): If you regularly find yourself looking at various types of text files in Notepad, add an “Open With Notepad” option to every file to make this faster.
-
[Stop Other User Accounts From Shutting Down Your PC](https://www.howtogeek.com/248742/how-to-prevent-specific-users-from-shutting-down-windows/): You can prevent specific user accounts on your PC from shutting it down by applying this registry hack.
-
[Block User Accounts From Running Specific Apps](https://www.howtogeek.com/8739/restrict-users-to-run-only-specified-programs-in-windows-7/): Using the registry, you can prevent other Windows user accounts from running specific applications on your system.
-
[Make Your Taskbar Buttons Always Switch to the Last Active Window](https://www.howtogeek.com/16334/make-the-taskbar-buttons-switch-to-the-last-active-window-in-windows-7/): This is my personal favorite. On Windows 7 and Windows 10, clicking your taskbar buttons normally shows you a thumbnail list of all your open windows for that application, if it has multiple windows open. The LastActiveClick hack makes a single click open your last active window for that application, saving you a click when switching windows. You can still hover over a taskbar icon to see previews of its open windows.
-
[Disable Windows 10’s Lock Screen](https://www.howtogeek.com/134620/how-to-disable-the-lock-screen-on-windows-8-without-using-group-policy/): If you don’t like swiping away the tablet-style lock screen and want to see a traditional sign-in screen every time you boot, sign out of, or lock your PC, this registry hack is for you. It was created for Windows 8 but still works on the latest versions of Windows 10.
-
[Add “Take Ownership” to the Context Menu](https://www.howtogeek.com/557/add-take-ownership-to-explorer-right-click-menu-in-vista/): On Windows, files are “owned” by users. If you’re an advanced user who changes file ownership frequently, you can add a “Take Ownership” command to the context menu to speed this up.
-
[Disable Aero Shake Minimizing of Windows](https://www.howtogeek.com/1497/disable-aero-shake-in-windows-7/): You can stop Windows 7 or Windows 10 from minimizing all your open windows whenever you shake a window’s title bar with this setting.
-
[Get the Old Volume Control Back on Windows 10](https://www.howtogeek.com/323371/how-to-get-the-old-volume-control-back-on-windows-10/): If you miss the Windows 7-style volume control, this registry hack will bring it back on Windows 10.
-
[Change the Manufacturer Name of Your PC](https://www.howtogeek.com/928/customize-the-manufacturer-support-info-in-windows-vista/): You can put your own name in the manufacturer field—which is especially cool if you built your own PC. You can even add your own logo.
-
[Remove the “3D Objects” Folder from This PC on Windows 10](https://www.howtogeek.com/331361/how-to-remove-the-3d-objects-folder-from-this-pc-on-windows-10/): Don’t like seeing the new “3D Objects” folder under This PC? This registry hack will remove it.
-
[Remove Folders From This PC on Windows 10](https://www.howtogeek.com/222057/how-to-remove-the-folders-from-%E2%80%9Cthis-pc%E2%80%9D-on-windows-10/): You can also hide the Desktop, Documents, Downloads, Music, Pictures, and Videos folders from the This PC view if you like.
-
[Remove OneDrive From File Explorer on Windows 10](https://www.howtogeek.com/225973/how-to-disable-onedrive-and-remove-it-from-file-explorer-on-windows-10/): If you don’t want to use OneDrive on Windows 10, this registry hack will remove its folder from File Explorer.
-
[Disable the “Low Disk Space” Check](https://www.howtogeek.com/349523/how-to-disable-the-low-disk-space-warning-on-windows/): Sick of Windows bugging you about low disk space on your PC? You can disable the check via the registry. This is particularly useful if Windows messes up and keeps warning you about a normally hidden recovery partition, for example.
-
[Stop Windows from Adding “- Shortcut” to New Shortcuts](https://www.howtogeek.com/802/remove-shortcut-text-from-new-shortcuts-in-vista/): Want to get rid of “- Shortcut” in the names of new shortcuts? Here you go.
-
[Disable SMBv1 on Windows 7 for Security](https://www.howtogeek.com/321072/how-to-disable-smbv1-and-protect-your-windows-pc-from-attack/): For security reasons, the old SMBv1 file sharing protocol is now disabled by default on Windows 8 and Windows 10. It’s still enabled by default on Windows 7 for compatibility reasons on business networks, but you can disable it for improved security.

We’ve covered [many other useful registry hacks](https://www.howtogeek.com/37920/the-50-best-registry-hacks-that-make-windows-better/) in the past. If you want to tweak something on Windows, just perform a quick web search, and there’s a good chance you’ll find a registry hack that tells you how to do it.