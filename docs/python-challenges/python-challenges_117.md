# **防止出现例如 6:3 和 5:1 的情况**

**如果** (score1 > 4 **或** score2 > 4) **且** abs(score1 - score2) > 2: **抛出** ValueError("分差必须 < 3，" +

"否则为无效比分")

**返回** score1, score2

从输入中提取出由 ':' 分隔的两个分数后，你继续进行转换。同样，你使用多步决策过程。根据规则，对于三分以下的分数，会使用一个简单的映射。这用字典来描述非常完美。从三分开始，可能出现平局、优势或赢得比赛的情况。

也有可能一名选手以四分获胜，而另一名选手最多只得两分。对于获胜消息，只需确定两位选手中谁得分更多。所描述的逻辑实现如下：

**定义** tennis_score(score, player1_name, player2_name):

points = extract_points(score)

第 4 章 字符串

score1 = points[0]

score2 = points[1]

**如果** score1 >= 3 **且** score2 >= 3:

**返回** generate_info(score1, score2, player1_name, player2_name)

**否则如果** score1 >= 4 **或** score2 >= 4:

**返回** "Game " + (player1_name **如果** (score1 > score2) **否则** player2_name)

**否则**:



