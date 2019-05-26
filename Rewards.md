### 奖励计算公式
reward = 活跃人数 / 总人数 * 基础金额 * （0.8~1.2）* 村落规模系数
### 规模系数计算公式
```
        if (players>5 && players<=10){
            return 1;
        }else if (players>10 && players<=15){
            return 1.2;
        }else if (players>15 && players<=20){
            return 1.5;
        }else if (players >20){
            return 1.7;
        }
        return 0.8;
```

