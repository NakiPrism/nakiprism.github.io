---
title: "可汗小点兵"
description: "用 C 语言写一个随机点名程序，从指定的 n 个人里随机抽 m 位去上早操。"
pubDate: 2025-12-02
categories: ["编程笔记"]
tags: ["C语言", "小工具"]
---
## 都去上早操！

## 骗你的天天查人不可能不去

这是一个随机选人程序，可以从指定的n个人中随机选出m位去做早操。
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
	// 六个人的名单
	char *people[] = {"王星", "王柏", "莫奈", "姚祉", "肖鑫", "石安"};
	int n, i, temp;
	int selected[6] = {0}; // 标记是否被选中
	
	// 初始化随机数种子
	srand((unsigned int)time(NULL));
	
	// 输入要抽取的人数
	printf("请输入要抽取的人数（1-6）：");
	scanf("%d", &n);
	
	// 验证输入合法性
	if (n < 1 || n > 6) {
		printf("输入错误！请输入1到6之间的数字。\n");
		return 1;
	}
	
	// 随机抽取n个人
	printf("抽取结果：");
	for (i = 0; i < n; i++) {
		// 生成0-5的随机数，直到找到未被选中的人
		do {
			temp = rand() % 6;
		} while (selected[temp] == 1);
		
		selected[temp] = 1; // 标记为已选中
		printf("%s ", people[temp]);
	}
	printf("\n");
	return 0;
}

```


