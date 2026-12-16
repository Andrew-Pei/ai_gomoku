> 📦 本仓库已统一收纳至总仓 [ai-courseware](https://github.com/Andrew-Pei/ai-courseware)，新地址：<https://andrew-pei.github.io/ai-courseware/ai_gomoku/>。此仓库仅作历史存档，后续更新请到总仓的 `ai_gomoku/` 目录。

# AI五子棋

这是一个基于HTML5 Canvas开发的五子棋游戏，实现了使用Minimax算法和Alpha-Beta剪枝的AI对手。

## 功能特点

### 🎮 游戏功能
- 标准15×15五子棋棋盘
- 玩家执黑先行，AI执白后手
- 完整的胜负判定系统
- 实时游戏状态提示
- 重新开始游戏功能
- 悔棋功能（可撤销玩家和AI的最后一步）

### 🤖 AI智能
- **Minimax算法**：实现经典的博弈树搜索算法
- **Alpha-Beta剪枝**：优化搜索效率，减少不必要的计算
- **三种难度级别**：
  - 简单（搜索深度2层）
  - 中等（搜索深度3层）
  - 困难（搜索深度4层）
- **智能评估函数**：基于连子数量、棋型等因素评分

### 🎨 界面设计
- 响应式布局，适配不同屏幕尺寸
- 美观的棋盘和棋子视觉效果
- 渐变背景和现代化的UI设计
- 清晰的玩家信息显示

## 游戏规则

1. 黑子先行，玩家执黑，AI执白
2. 在棋盘交叉点点击空位置放置棋子
3. 横、竖、斜任意方向先连成五子者获胜
4. 棋盘填满未分胜负则为平局

## 技术实现

### 核心算法
```javascript
// Minimax算法伪代码
function minimax(board, depth, isMaximizing, alpha, beta) {
    if (深度为0或游戏结束) return 评估棋盘();
    
    if (是最大化玩家) {
        for (每个可能的走法) {
            执行走法;
            eval = minimax(新棋盘, 深度-1, false, alpha, beta);
            撤销走法;
            maxEval = max(maxEval, eval);
            alpha = max(alpha, eval);
            if (beta <= alpha) break; // Alpha-Beta剪枝
        }
        return maxEval;
    } else {
        // 最小化玩家类似逻辑
    }
}
```

### 评估函数
评估函数考虑以下因素：
- 连子数量（二连、三连、四连、五连）
- 棋型活性（活棋、冲棋）
- 阻挡情况
- 不同棋型的权重分配

## 文件结构
```
gomoku-minimax/
│
├── index.html          # 主游戏文件（包含所有代码）
├── README.md           # 项目说明文档
└── 无需其他依赖文件
```

## 使用方法

1. 将代码保存为`index.html`文件
2. 用现代浏览器打开该文件
3. 选择AI难度级别
4. 点击棋盘交叉点落子
5. 享受与AI的对战！

## 浏览器兼容性

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 技术栈

- **前端**：HTML5, CSS3, JavaScript
- **图形**：Canvas 2D API
- **算法**：Minimax, Alpha-Beta剪枝
- **样式**：CSS Grid, Flexbox, 渐变

## 开发特点

1. **性能优化**：
   - 使用Alpha-Beta剪枝减少搜索空间
   - 限制搜索范围到已有棋子周围
   - 合理的搜索深度控制

2. **代码结构**：
   - 模块化的函数设计
   - 清晰的变量命名
   - 详细的注释说明

3. **用户体验**：
   - 流畅的动画效果
   - 直观的操作界面
   - 即时的状态反馈

## 扩展可能性

- 添加音效和更多动画效果
- 实现游戏回放功能
- 增加更多AI算法比较
- 添加在线对战功能
- 支持保存游戏进度

## 许可证

MIT License - 可自由使用和修改

---

享受与AI的五子棋对战吧！🎯