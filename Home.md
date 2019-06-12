# 自动化服务内部接口汇总
 临床研究自动化系统 Clinical Research Automation System
---

# 通用功能 
## 第三方OCR封装

    1. 第三方OCR设置
    2. OCR结果查询
    3. OCR请求发起
       3.1 并发请求控制
       3.2 相同请求结果复用
       3.3 调用第三方接口
    4. OCR结果解析
    5. OCR结果保存(限时存储？)
    
## 安全验证

    1. 鉴权设置
    2. token验证
    
## 日志

    1.日志配置
    2.日志调用

# 1. 图片增强

图片增强模块内部流程
```flow    
st=>start: API调用开始
e=>end: API数据返回
op1=>operation: 转正
cond1=>condition: 转正?
op1_1=>operation: 第三方OCR
op2=>operation: 仿射变换
cond2=>condition: 仿射变换?
op3=>operation: 透视变换
cond3=>condition: 透视变换?
op_img=>operation: 图像处理

op4=>operation: 去阴影
cond4=>condition: 去阴影?
op5=>operation: 降噪
cond5=>condition: 降噪?
op6=>operation: 对比度
cond6=>condition: 对比度?
st->cond1
cond1(yes,right)->op1
op1(right)->op1_1
op1_1->op_img
cond1(no)->cond2
cond2(yes,right)->op2
op2->op_img
cond2(no)->cond3
cond3(yes,right)->op3
cond3(no)->cond4
op3(right)->op_img
op_img->cond4
cond4(yes)->op4
cond4(no,left)->cond5
op4->cond5
cond5(yes)->op5
cond5(no,left)->cond6
op5->cond6
cond6(yes)->op6
op6->e
cond6(no,left)->e
```
##1.1 转正-字体向上功能
    1. 调用OCR
    2. 结果解析
    3. 图像处理
    
##1.2 仿射变换-角度调整
    1. 文档图像角度判定（HOW）
    2. 图像处理
##1.3 透视变换
    1. 文档图像透视矩阵计算（HOW）
    2. 图像处理  
##1.4 阴影消除
    1. 自适应阴影消除
##1.5 降噪处理
    1. 噪点消除
##1.3 对比度优化
    1. 对比度优化
    
#2. OCR
    模块内部调用流程
```flow    
st=>start: API调用开始
e=>end: API数据返回
op1=>operation: OCR调用
cond1=>condition: 矫正?
op2=>operation: 矫正模板匹配
op3=>operation: 矫正处理
op4=>operation: 矫正结果保存

st->op1
op1->cond1
cond1(yes,right)->op2
cond1(no)->e
op2(right)->op3
op3->op4
op4(left)->e
```
##2.1 OCR调用
    1. 第三方OCR调用
    2. 文档解析
##2.2 文档矫正
    1. 矫正模板匹配
    2. 矫正处理
    
#3. 文档分类

##3.1 分类模型训练
    1. 单tag分类模型
    2. 多tag分类模型
    3. 分词模型
##3.2 分类模型使用
    1. 文档解析
    2. 分词
    3. Word Embedding
    4. 模型调用
    5. 结果解析
模块内部调用流程
```flow    
st=>start: API调用开始
e=>end: API数据返回
op1=>operation: 文档解析
op2=>operation: 分词
op3=>operation: Embedding
op4=>operation: 分类模型调用
op5=>operation: 分类结果解析
st->op1
op1->op2
op2->op3
op3->op4
op4->op5
op5->e
```  
#4. 数据抓取
    1. 文档解析
    2. 抓取模板匹配
    3. 数据抓取处理
       3.1 抓取规则加载
       3.2 独立变量数据抓取
       3.3 分组变量数据抓取
    4. 抓取结果处理