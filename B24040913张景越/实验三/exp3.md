# C程序设计实验

---
姓名 ： 张景越
学号 ： B24040913
日期 ： 2026.12.24

---


## exp3.1   文件内容显示
``` bash

#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <filename>\n", argv[0]);
        return 1;
    }
    FILE *fp = fopen(argv[1], "r");
    if (fp == NULL) {
        perror(argv[1]);
        return 1;
    }
    int ch;
    while ((ch = fgetc(fp)) != EOF) {
        putchar(ch);
    }
    fclose(fp);
    return 0;
}

```

![](./display.png)


---

## exp3.2 显示当前目录文件

``` bash
#include <stdio.h>
#include <dirent.h>

int main(void)
{
    DIR *dir = opendir(".");
    if (dir == NULL) {
        perror("opendir");
        return 1;
    }
    struct dirent *entry;
    while ((entry = readdir(dir)) != NULL) {
        printf("%s\n", entry->d_name);
    }
    closedir(dir);
    return 0;
}


```


![](./list.png)


---

## exp3.3 改变当前工作目录

```bash
#include <stdio.h>
#include <unistd.h>
#include <limits.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <directory>\n", argv[0]);
        return 1;
    }
    if (chdir(argv[1]) != 0) {
        perror("chdir");
        return 1;
    }
    char cwd[4096];
    if (getcwd(cwd, sizeof(cwd)) != NULL) {
        printf("Current working directory: %s\n", cwd);
    }
    return 0;
}

```





![](./chdir.png)



传入的参数为上级目录的通配符, 与pwd命令显示不同，可知该进程目录已发生改变。


---


## clean

![](./clean.png)


clean 完成后的文件变化如上图所示。


###  小结

linux c编程提供了系统调用的接口函数，可以实现一些基本的文件夹和文本操作，甚至可以看到一些常用命令如cat 和 cd ,ls 的实现。
