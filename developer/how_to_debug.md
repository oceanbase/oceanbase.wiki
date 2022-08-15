GDB is a great tools for debugging. Here we give a few steps for advice.
1. find the pid of observer
`ps -ef | grep observer`

![image](https://user-images.githubusercontent.com/18351861/184635077-18818258-7c32-4af0-979a-d28915bbf8c8.png)

2. gdb attach PID
```
cd ~/path_of_ob_dir
gdb attach {YOUR_OBSERVER_PID}
```

use gdb to set a break point in where your want to debug,  make sure your sql would go across with the break point. just like
 
![image](https://user-images.githubusercontent.com/18351861/184635109-317e0b6b-4474-420c-964a-f6d160f57d91.png)

3. run  your sql and it would stop where you set a break point

![image](https://user-images.githubusercontent.com/18351861/184635142-f670e638-8a89-4057-afb7-dedb4fdc4294.png)
