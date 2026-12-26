<p align="center"><a href="https://zj57.github.io/neural-boundary/"><img src="assets/mark.svg" width="72" height="72" alt="界线"></a></p>

<h1 align="center">界线 · 神经网络实验室</h1>

<p align="center">在画布上添一个点，看神经网络怎样重新划分蓝色和橙色区域。</p>
<p align="center">
  <strong><a href="https://zj57.github.io/neural-boundary/">在线体验 · 开始训练 ↗</a></strong>
  &nbsp; · &nbsp; <a href="src/model.js">神经网络源码</a>
  &nbsp; · &nbsp; <a href="#本地运行">本地运行</a>
</p>

[![双螺旋分类的实际画面。左侧是 216 个训练点和决策边界，右侧是参数与损失曲线。](docs/overview.png)](https://zj57.github.io/neural-boundary/)

## 同一组点，为什么会画出两条边界？

打开实验，先看双螺旋中心的橙色点。右图的浅色边界绕进了两条螺旋之间。关掉「加入非线性特征」后，重新训练 32 轮，边界变成了左图的样子。

| 仅输入坐标 | 加入非线性特征 |
| :---: | :---: |
| ![只用坐标时，边界穿过了两簇样本](docs/coordinates.png) | ![加入非线性特征后，边界沿螺旋弯曲](docs/expanded.png) |
| 测试集答对 **113 / 160** 个点 | 测试集答对 **157 / 160** 个点 |

两次都使用 216 个训练点、8% 噪声、16 个隐藏层神经元和 0.025 的学习率。额外特征包括坐标乘积、半径平方和正弦值。数字来自固定种子的合成数据，只适合比较这次实验。

## 可以动手试什么

- **改样本。** 选择蓝点、橙点或擦除，在画布上点击。也可以用方向键移动光标，按回车编辑。保留当前权重，继续训练就能看到边界移动。
- **看学习过程。** 切换同心圆、波纹或交叉象限，重新初始化后按「单步」训练一轮。观察损失曲线，以及训练集和测试集的准确率差异。
- **保存模型。** 导出 JSON，保留样本、权重、参数和训练轮次。载入后可重现预测，优化器状态和历史损失会重新开始。

[训练代码](src/model.js) 使用单隐藏层网络、二元交叉熵和小批量 Adam。[画布与控件](src/app.js) 把预测值映射成颜色，浅色区域表示两类得分接近。

## 本地运行

所有计算都在浏览器里完成，无需 API 密钥或第三方依赖。用 Python 3 在本机启动静态服务器。

```sh
git clone https://github.com/zj57/neural-boundary.git
cd neural-boundary
python3 -m http.server 8000 --bind 127.0.0.1
```

打开 <http://127.0.0.1:8000/>。刷新前请导出需要保留的数据。用 Node.js 22 或更高版本在仓库根目录执行 `npm test`，可验证[样本生成、特征对照、梯度校验和模型存取](test/model.test.mjs)。

<details>
<summary>算法来源与改动</summary>

本版的前馈、反向传播和权重结构改编自 neural-net-js 的 `neural-net.js`，版本 `f4f2c8186e6a9badd6610001a21f1b350d1d5f8c`，适用 [Unlicense](licenses/upstream.txt)。改用浏览器原生定长数组，新增偏置、特征变换、评估、交互绘制和模型文件，不需要原来的矩阵依赖。

</details>

---

[在线体验 ↗](https://zj57.github.io/neural-boundary/)　·　[更多 AI 实验](https://zj57.github.io/#projects)　·　[ZJ57](https://github.com/zj57)
