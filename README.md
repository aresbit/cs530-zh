# CS 530: 几何与概率方法 · 中文翻译版

> **Geometric and Probabilistic Methods in Computer Science — Chinese Translation**
>
> 原课程: University of New Mexico, Fall 2015
> 主讲: Lance Williams

## 关于本项目

本项目是对 UNM CS 530 课程讲义的系统性中文翻译，涵盖**信息论**与**线性系统理论**两大模块，共 30 章。

原课程页面: https://www.cs.unm.edu/~williams/cs530f15.html

## 在线阅读

访问 GitHub Pages: `https://aresbit.github.io/cs530-zh/`

## 目录

### 概率论与信息论 (ch01-ch10)
离散/连续随机变量、随机变量之和/差/函数/变换、香农熵、互信息、信源编码、谱定理、马尔可夫链

### 随机场与复分析 (ch11-ch13)
有记忆信源、马尔可夫随机场、复数

### 傅里叶分析 (ch14-ch22)
线性平移不变算子、谐波信号、傅里叶变换、对称性与定理、采样定理、DFT、循环矩阵

### 应用与进阶 (ch23-ch30)
PDE 数值解、PCA、JPEG 压缩、颜色理论、框架理论、小波变换

## 本地构建

```bash
# 安装 Jekyll
gem install jekyll bundler

# 启动本地服务器
cd docs
jekyll serve
```

## 数学渲染

本站使用 **MathJax 3** + **kramdown** 渲染 LaTeX 数学公式。所有公式使用 `$$...$$` 格式。
数学 QA 脚本位于 `scripts/` 目录。

## 许可

翻译文本采用 CC BY-NC-SA 4.0 许可。原始课程内容版权归 UNM / Lance Williams 所有。

## 致谢

感谢 Lance Williams 教授公开分享这份精彩的课程资料。
