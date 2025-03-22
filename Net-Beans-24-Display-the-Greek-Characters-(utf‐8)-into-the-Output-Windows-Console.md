### 1. Change 

### 2. Change NetBeans' Output Encoding in Configuration File
Since the Output Window does not support UTF-8 by default, you can try forcing it globally:
1. Close NetBeans.
2. Open the NetBeans configuration file: C:\Program Files\NetBeans-24\etc\netbeans.conf
3. Open netbeans.conf in a text editor (Notepad++ or VS Code). Find the line starting with: netbeans_default_options=
4. Append this option at the end (inside the quotes): -J-Dfile.encoding=UTF-8
5. Save the file and restart NetBeans.

Example: netbeans_default_options="... -J-Dfile.encoding=UTF-8"

Navigate to: